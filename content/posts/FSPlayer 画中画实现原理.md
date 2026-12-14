---
title: "FSPlayer 画中画实现原理"
date: 2026-12-07T17:40:00+08:00
lastmod: 2026-12-07T17:40:00+08:00
draft: false
authorLink: "https://github.com/faimin"
description: "本文是 Kimi 对 [FSPlayer](https://github.com/debugly/fsplayer) 画中画实现的分析"
tags: ["iOS", "Picture-in-Picture", "画中画", "PiP", "实现原理"]
categories: ["实现原理"]

images: []
featuredImage: ""
featuredImagePreview: "/images/pip/cangyuantu.jpg"
---

**Picture-in-Picture**实现

<!--more-->

  >本文是 Kimi 对 [FSPlayer](https://github.com/debugly/fsplayer) 画中画的分析


## FSPlayer 画中画实现架构

FSPlayer 基于 **ijkplayer** 构建，使用 FFmpeg 8 解码，其画中画实现采用了 **AVSampleBufferDisplayLayer 桥接方案**，将 FFmpeg 解码的视频帧通过 Metal 渲染后，喂给系统的 `AVSampleBufferDisplayLayer`，再由 `AVPictureInPictureController` 托管。

---

### 1. 核心架构分层

```
┌─────────────────────────────────────────────────────────────┐
│                    FSPlayer (控制层)                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  AVPictureInPictureController (系统画中画控制器)       │   │
│  │  • delegate: FSPlayer                                 │   │
│  │  • contentSource: AVPictureInPictureControllerContentSource │
│  └─────────────────────────────────────────────────────┘   │
│                           │                                  │
│  ┌────────────────────────▼─────────────────────────────┐   │
│  │           FSMetalView (渲染视图层)                     │   │
│  │  ┌───────────────────────────────────────────────┐   │   │
│  │  │  AVSampleBufferDisplayLayer (画中画内容层)      │   │   │
│  │  │  • 接收渲染后的视频帧                           │   │   │
│  │  │  • controlTimebase 控制播放进度                 │   │   │
│  │  └───────────────────────────────────────────────┘   │   │
│  │  ┌───────────────────────────────────────────────┐   │   │
│  │  │  Metal 渲染管线                                 │   │   │
│  │  │  • 将 AVFrame 转为 CVPixelBuffer               │   │   │
│  │  │  • 硬件解码零拷贝上传                           │   │   │
│  │  └───────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────┘   │
│                           │                                  │
│  ┌────────────────────────▼─────────────────────────────┐   │
│  │              FFmpeg 解码层                            │   │
│  │  • 软解码 / VideoToolbox 硬解码                     │   │
│  │  • 输出 AVFrame (YUV/RGB)                           │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

### 2. 关键实现代码分析

#### 2.1 FSPlayer 中的画中画控制器管理

在 `FSPlayer.m` 中，FSPlayer 实现了两个关键协议：

```objc
@interface FSPlayer () <AVPictureInPictureControllerDelegate, 
                        AVPictureInPictureSampleBufferPlaybackDelegate>
```

**初始化画中画控制器**（幂等设计）：

```objc
- (BOOL)preparePictureInPictureController
{
    if (_pipController) {
        return YES;  // 已初始化，直接返回
    }
    
    // 1. 检查系统支持
    if (![self isPictureInPictureSupported]) {
        return NO;
    }
    
    // 2. 从渲染视图获取画中画内容层
    UIView<FSVideoRenderingProtocol> *view = (UIView<FSVideoRenderingProtocol> *)self.view;
    if (![view preparePictureInPicture]) {
        return NO;
    }
    
    // 3. 获取 AVSampleBufferDisplayLayer
    CALayer *contentLayer = [view pictureInPictureContentLayer];
    
    // 4. 创建内容源
    AVPictureInPictureControllerContentSource *source =
        [[AVPictureInPictureControllerContentSource alloc] 
            initWithSampleBufferDisplayLayer:(AVSampleBufferDisplayLayer *)contentLayer
                          playbackDelegate:self];
    
    _pipContentSource = source;  // 强引用持有
    _pipController = [[AVPictureInPictureController alloc] initWithContentSource:source];
    _pipController.delegate = self;
    _pipController.requiresLinearPlayback = NO;  // 允许用户拖拽进度
    
    return _pipController != nil;
}
```

#### 2.2 播放状态同步机制

**关键问题**：AVKit 会缓存代理方法的返回值，必须调用 `invalidatePlaybackState` 强制刷新。

```objc
- (void)syncPictureInPicturePlaybackState
{
    if (@available(iOS 15.0, macOS 12.0, *)) {
        if (!_pipController) return;
        
        void (^work)(void) = ^{
            // 1. 更新内容层的时间轴
            UIView<FSVideoRenderingProtocol> *view = (UIView<FSVideoRenderingProtocol> *)self.view;
            if ([view respondsToSelector:@selector(updatePictureInPictureTimebaseWithTime:rate:)]) {
                [view updatePictureInPictureTimebaseWithTime:self.currentPlaybackTime
                                                        rate:self.isPlaying ? 1.0f : 0.0f];
            }
            // 2. 通知系统重新查询播放状态
            [self->_pipController invalidatePlaybackState];
        };
        
        if ([NSThread isMainThread]) {
            work();
        } else {
            dispatch_async(dispatch_get_main_queue(), work);
        }
    }
}
```

#### 2.3 AVPictureInPictureSampleBufferPlaybackDelegate 实现

```objc
// 用户点击画中画播放/暂停按钮
- (void)pictureInPictureController:(AVPictureInPictureController *)controller
                       setPlaying:(BOOL)playing
{
    if (playing) {
        [self play];   // 恢复 FFmpeg 解码
    } else {
        [self pause];  // 暂停解码
    }
}

// 提供可播放的时间范围（用于显示进度条）
- (CMTimeRange)pictureInPictureControllerTimeRangeForPlayback:(AVPictureInPictureController *)controller
{
    NSTimeInterval duration = self.duration;
    if (duration > 0 && isfinite(duration)) {
        return CMTimeRangeMake(kCMTimeZero, CMTimeMakeWithSeconds(duration, 600));
    }
    return kCMTimeRangeInvalid;  // 直播/未知时长不显示进度
}

// 当前是否暂停（系统缓存，需配合 invalidatePlaybackState 使用）
- (BOOL)pictureInPictureControllerIsPlaybackPaused:(AVPictureInPictureController *)controller
{
    return ![self isPlaying];
}

// 用户点击快进/快退按钮
- (void)pictureInPictureController:(AVPictureInPictureController *)controller
                    skipByInterval:(CMTime)skipInterval
                 completionHandler:(void (^)(void))completionHandler
{
    NSTimeInterval target = self.currentPlaybackTime + CMTimeGetSeconds(skipInterval);
    // 边界检查...
    self.currentPlaybackTime = target;
    completionHandler();
}
```

---

### 3. FSVideoRenderingProtocol 中的画中画接口

渲染视图必须实现以下接口来支持画中画：

```objc
@protocol FSVideoRenderingProtocol <FSVideoOutputProtocol>

#if !TARGET_OS_TV
// 准备画中画内容层（幂等）：创建 AVSampleBufferDisplayLayer 并挂进视图层级
- (BOOL)preparePictureInPicture;

// 返回 AVSampleBufferDisplayLayer
- (nullable CALayer *)pictureInPictureContentLayer;

// 画中画是否正在运行：YES 时渲染视图应持续把画面喂给内容层
@property(nonatomic) BOOL pictureInPictureActive;

// 即将停止画中画：恢复源层几何
- (void)pictureInPictureWillStop;

// 是否允许把画面喂给画中画内容层
@property(nonatomic) BOOL pictureInPictureFeedEnabled;

// 同步画中画内容层的播放时间轴
// 内容层带 controlTimebase：设定 rate 后会自动按墙钟推进
- (void)updatePictureInPictureTimebaseWithTime:(NSTimeInterval)time rate:(float)rate;
#endif

@end
```

---

### 4. 渲染层（FSMetalView）的关键职责

虽然我没有直接看到 `FSMetalView.m` 的实现，但从 `ijksdl_vout_metal.m` 可以推断其工作流程：

```objc
// 视频帧从 FFmpeg 到达渲染层
static int vout_display_overlay_l(SDL_Vout *vout, const Frame *frame, SDL_TextureOverlay *sub_overlay)
{
    // 1. 将 AVFrame 打包为 FSOverlayAttach
    FSOverlayAttach *attach = [[FSOverlayAttach alloc] init];
    attach.avframe = av_frame_clone(av_frame);  // 克隆帧数据
    attach.w = frame->disp_w;
    attach.h = frame->disp_h;
    // ...
    
    // 2. 交给渲染视图显示
    [gl_view displayAttach:attach];
    
    // 3. 如果画中画激活，同时喂给 AVSampleBufferDisplayLayer
    if (view.pictureInPictureActive && view.pictureInPictureFeedEnabled) {
        // 将渲染后的 CVPixelBuffer 封装为 CMSampleBuffer
        // 调用 [displayLayer enqueueSampleBuffer:]
    }
}
```

---

### 5. 生命周期与状态管理

#### 5.1 进入画中画

```
用户点击 PiP 按钮
    ↓
startPictureInPicture
    ↓
preparePictureInPictureController (幂等)
    ↓
syncPictureInPicturePlaybackState (同步初始状态)
    ↓
[pipController startPictureInPicture]
    ↓
系统回调 willStart → didStart
    ↓
pictureInPictureStateDidChange:YES
    ↓
view.pictureInPictureActive = YES (开始持续喂帧)
```

#### 5.2 退出画中画

```
用户点击关闭或返回应用
    ↓
系统回调 willStop
    ↓
view pictureInPictureWillStop (恢复源层几何)
    ↓
系统回调 didStop
    ↓
pictureInPictureStateDidChange:NO
    ↓
view.pictureInPictureActive = NO (停止喂帧)
```

#### 5.3 后台处理

```objc
- (void)applicationWillResignActive
{
#if TARGET_OS_IOS
    if (self.isPictureInPictureActive)
        return;  // 画中画激活时不暂停播放
#endif
    // 正常后台处理...
}
```

---

### 6. 关键设计亮点

| 设计点 | 说明 |
|--------|------|
| **幂等初始化** | `preparePictureInPictureController` 可重复调用，避免重复创建 |
| **强引用持有** | `_pipContentSource` 强引用，防止系统启动时内容源被释放 |
| **状态同步** | `syncPictureInPictureState` 统一处理时间轴更新和状态失效 |
| **后台保活** | 画中画激活时跳过正常的后台暂停逻辑 |
| **恢复回调** | `pictureInPictureRestoreUIHandler` 交给宿主处理界面恢复 |
| **直播兼容** | 未知时长返回 `kCMTimeRangeInvalid`，不显示进度条 |

---

### 7. 使用方式

```objc
// 检查支持
if ([player isPictureInPictureSupported]) {
    // 启动画中画
    [player startPictureInPicture];
    
    // 监听状态变化
    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(pipStateChanged:)
                                                 name:FSPlayerPictureInPictureStateDidChangeNotification
                                               object:player];
}

// 停止
[player stopPictureInPicture];
```

这种设计将 FFmpeg 的灵活性与系统原生画中画体验完美结合，既支持所有 FFmpeg 格式，又提供了系统级的悬浮窗播放能力。