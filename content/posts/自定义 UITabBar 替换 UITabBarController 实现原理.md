---
title: "自定义 UITabBar 替换 UITabBarController 实现原理"
date: 2026-12-19T23:06:00+08:00
lastmod: 2026-12-19T23:06:00+08:00
draft: false
description: "从私有 KVC 替换系统 tabBar，到保留 UITabBarController、隐藏原生底栏并由独立视图自绘底栏的架构演进"
tags: ["iOS", "UIKit", "UITabBarController", "架构", "实现原理"]
categories: ["实现原理"]

images: []
featuredImage: ""
featuredImagePreview: ""
---

项目里常常需要把 `UITabBarController` 默认的底栏换成设计稿的样式：自定义背景、渐变、选中光效、远程主题底图、特殊角标，甚至不同的点击与双击语义。

常见的做法有两种：

1. **私有替换**：通过 KVC 改写 `UITabBarController` 的 `tabBar`，重写 `tabBar` getter 返回自定义的 `UITabBar` 子类，再在子类里屏蔽系统绘制。
2. **公开 API 共存**：继续让 `UITabBarController` 管理页面和导航栈，原生 `tabBar` 仍归 UIKit 所有，只用公开 API 把它隐藏；自定义底栏则是一个普通 `UIView`，由控制器负责挂载、布局、转场协调和安全区补偿。

本文以主 Tab 底栏从私有替换迁移为独立自绘视图的实践为例，拆解第二种方案的实现原理与关键细节。

<!--more-->

## 一、私有替换的老路为什么越来越难走

改造前的实现大致是这样：

```objc
- (CustomTabBar *)__tabBar {
    if (!___tabBar) {
        ___tabBar = [[CustomTabBar alloc] initWithFrame:...];
        ___tabBar.tabbarController = self;
        // 通过 KVC 改写系统只读属性
        [self setValue:___tabBar forKey:@"tabBar"];
    }
    return ___tabBar;
}

// 重写系统 getter，外面拿到的都是自定义对象
- (CustomTabBar *)tabBar {
    return self.__tabBar;
}
```

`CustomTabBar` 继承自 `UITabBar`，为了不让系统渲染自己的东西，还要做一堆额外操作：

- 重写 `setItems:` / `setItems:animated:` 为空实现；
- 在 `layoutSubviews` 里遍历 `self.subviews`，把除自己背景视图之外的子视图全部隐藏；
- 重写 `hitTest:withEvent:` 兜底点击命中；
- 重写 `setHidden:`，在视图被系统移出层级后偷偷重新挂载。

这种做法在旧系统上可以工作，但有几个根本问题：

- **所有权混乱**：对象是 `UITabBar`，管理者却还是 `UITabBarController`。系统仍会往它上面设置 items、调整 frame、修改安全区和转场状态，自定义逻辑只能不断“抵消”系统行为。
- **依赖私有实现**：KVC 写入 `tabBar` 本身就不是公开契约，隐藏系统子视图的遍历方式更是依赖 UIKit 内部层级，系统升级或新模式（例如 iPad 侧栏模式）都可能让假设失效。
- **状态双写**：绘制层和控制器各存一份选中状态，容易出现页面已切换、装饰没跟上，或者点击被路由到旧 Tab 的问题。
- **生命周期耦合**：`setHidden:` 里隐式重新挂载视图，会让视图的方法承担本不该承担的职责。

所以真正的迁移目标不是“换一个类名”，而是**把所有权还给 UIKit，把自绘、显隐、转场和安全区统一交给主 Tab 控制器协调**。

## 二、总体架构

新方案保留 `CustomTabBarController : UITabBarController` 的继承链和职责：页面列表、选中页面、每个 Tab 的导航栈仍由 UIKit 管理。变化的是底栏拆成了三层：

- **系统原生 `UITabBar`**：仍然存在，但被公开 API 隐藏，不参与显示和点击；
- **`CustomTabBarView`**：独立的 `UIView`，只负责视觉绘制与点击上报；
- **`CustomTabBarController`**：唯一协调者，负责选中同步、显隐合并、布局、转场动画和安全区补偿。

```mermaid
flowchart TD
    subgraph Host["CustomTabBarController 继承 UITabBarController"]
        Ctrl["唯一协调者：选中、显隐、转场、安全区"]
        Native["系统原生 UITabBar：UIKit 持有，公开 API 隐藏"]
        Nav["子页面导航栈 CustomTabNavigationController"]
        Bar["CustomTabBarView：独立绘制层 UIView"]
    end

    Bar --> Background["背景层：常规渐变或远程主题底图"]
    Bar --> Selection["选中装饰：共享选中光效"]
    Bar --> Stack["UIStackView 等宽排列"]
    Stack --> Item1["CustomTabBarItem"]
    Stack --> Item2["CustomTabBarItem"]

    Item1 -->|"点击上报 didSelectType"| Ctrl
    Ctrl -->|"回写 selectIndexType"| Bar
    Item1 -->|"单击或双击通知"| Listener["业务模块监听者"]
    Nav -->|"willShow 或 didShow"| Ctrl
    Ctrl -->|"底部安全区增量补偿"| Nav
    Owner["业务方按 Owner 登记隐藏请求"] --> Ctrl
    Ctrl -->|"按 bounds 与 center 布局"| Bar
```

各角色职责对比如下：

| 维度 | 私有替换方案 | 公开 API 共存方案 |
| --- | --- | --- |
| 系统 tabBar 所有权 | KVC 替换 + 重写 getter | 仍归 UIKit 所有 |
| 隐藏系统栏方式 | 清空 items、遍历隐藏系统子视图 | iOS 18+ `setTabBarHidden:animated:`，旧系统 `hidden` |
| 自绘层身份 | `UITabBar` 子类 | 普通 `UIView` |
| 选中状态来源 | 绘制层与控制器各存一份 | 以系统 `selectedViewController` 为唯一事实来源 |
| 转场协调 | 依赖系统 tabBar 自身行为 | 控制器显式注册 transition coordinator |
| 安全区补偿 | 由系统栏占位间接承担 | 控制器按实测遮挡做增量补偿并记录所有权 |
| 系统升级风险 | 依赖 UIKit 内部层级和私有契约 | 只使用公开 API，影响面小 |

## 三、隐藏原生底栏：用公开 API 而不是私有替换

改造后不再访问 `tabBar` 的 KVC 键，也不再重写 getter。原生栏的隐藏分系统版本处理：

```objc
- (void)_hideNativeTabBar {
    // iOS 18 起使用公开隐藏接口；旧系统仅操作公开 UIView.hidden 属性。
    if (@available(iOS 18.0, *)) {
        if (!self.isTabBarHidden) {
            [self setTabBarHidden:YES animated:NO];
        }
    } else {
        self.tabBar.hidden = YES;
    }
}
```

在 iOS 18 上还会显式把 `mode` 设为 `UITabBarControllerModeTabBar`，避免平板上系统自动切换成侧栏模式后出现系统栏与自绘栏重复展示。`viewDidLayoutSubviews` 中会再次调用隐藏逻辑，防止旋转、容器尺寸变化或系统重新布局时原生栏“复活”。

这里的核心收益是：**系统栏仍然占位在 UIKit 的视图体系里，但我们只把它当作一个普通的、隐藏的视图，不再干涉它的内部状态。**

## 四、自绘底栏：布局几何与点击数据流

### 1. 布局：用 bounds 和 center，而不是 frame

`CustomTabBarView` 作为 `UITabBarController.view` 的直接子视图，位置完全由控制器计算：

```objc
CGFloat height = 60 + self.view.safeAreaInsets.bottom;
CGRect bounds = self.view.bounds;
// 使用 bounds/center 布局，避免设置 frame 时受到转场 transform 影响。
self.customTabBarView.bounds = CGRectMake(0, 0, CGRectGetWidth(bounds), height);
self.customTabBarView.center = CGPointMake(CGRectGetMidX(bounds),
                                           CGRectGetMaxY(bounds) - height / 2);
[self.view bringSubviewToFront:self.customTabBarView];
```

为什么不用 `frame`？因为底栏在隐藏或转场时会带有 `transform`，而 `frame` 是经过 `transform` 变换后的结果。用 `bounds` 和 `center` 才能拿到未变换的真实几何信息，避免隐藏动画或交互返回时把高度算错。高度为 `60pt 内容区 + 底部安全区`，背景视图铺满整个区域，因此 Home Indicator 区域仍保持原来的视觉延伸。

### 2. 点击与选中：单向数据流

绘制层不再直接修改选中状态。`CustomTabBarItem` 的点击只通过 `CustomTabBarView` 上报业务类型 `CustomTabType`，由主控制器完成页面选择，再从系统最终的 `selectedViewController` 回写绘制层：

```mermaid
sequenceDiagram
    participant U as 用户
    participant I as CustomTabBarItem
    participant V as CustomTabBarView
    participant C as CustomTabBarController
    participant T as UIKit UITabBarController

    U->>I: 点击某个 Tab
    I->>V: tabBarItem didSelectWithType
    alt 不是当前选中项
        V->>C: didSelectType 业务类型
        C->>T: selectedIndex 或业务类型入口
        T-->>C: 更新 selectedViewController
        C->>C: _synchronizeSelection
        C->>V: selectIndexType 等于当前页面类型
        C->>C: _refreshCustomBar 并执行 selectedChangeBlock
    else 点击当前选中项
        V->>V: 发送 CustomTabSingleTapNotification
    end
    Note over I,V: 选中项双击发送 CustomTabDoubleTapNotification
```

这样做的关键点是**单一事实来源**。页面是否切换、图标是否选中、选中装饰落在哪一项，最终都以 `selectedViewController.customTabType` 为准。程序化切换、业务类型切换、系统导航栈移除页面时，不会出现“页面已经变了，但装饰还在旧位置”的分叉。

还有一个细节：UIKit 的 `selectedIndex` 和 `selectedViewController` 两个 setter 在内部会互相调用。为了做到一次外部请求只同步一次、只回调一次，控制器用合并标记包住两个 setter：

```objc
- (void)setSelectedIndex:(NSUInteger)selectedIndex {
    BOOL wasUpdatingSelection = self.updatingSelection;
    self.updatingSelection = YES;
    [super setSelectedIndex:selectedIndex];
    self.updatingSelection = wasUpdatingSelection;
    if (!wasUpdatingSelection) {
        [self _synchronizeSelection];
    }
}
```

`_synchronizeSelection` 执行前标记已经恢复，因此业务方在 `selectedChangeBlock` 里合法地再次切换 Tab 时，内层请求可以正常同步，不会被外层的旧请求覆盖。

### 3. 实现拆分：绘制层只管绘制

`CustomTabBarView` 内部是标准的 `UIStackView` 等宽布局：渐变背景、远程主题底图、共享选中装饰、若干 `CustomTabBarItem`。它只维护自身创建的视图，不再需要遍历或隐藏 UIKit 的系统子视图。业务配置变化时，一份去重后的有效入口列表同时决定控件顺序和控制器创建的页面；已选中的入口被移除时回退到第一个可用入口，仍存在的导航栈按业务类型复用。

## 五、显隐管理：导航原因与业务原因合并

底栏不能简单按“导航栈是否大于 1”来隐藏。例如某个 Tab 的根页 `hidesBottomBarWhenPushed = YES`，或者业务方（比如语音房）主动要求隐藏底栏时，规则都不同。

新实现把隐藏原因拆成两类，最终取并集：

- **导航原因**：从导航栈底到目标页之间，只要任意页面设置了 `hidesBottomBarWhenPushed`，底栏保持隐藏；转场过程中目标页取当前转场目标，而不是导航栈当前最顶层。
- **业务原因**：业务方通过 `setTabBarHidden:forOwner:` 按 owner 登记隐藏请求，owner 存入弱引用哈希表；恢复时只移除自己的请求，不会误伤导航原因或其他 owner。

```mermaid
flowchart TD
    A["刷新底栏显隐"] --> B["读取 hiddenOwners 弱引用表"]
    B --> C{"存在有效业务隐藏请求?"}
    C -->|是| H["customBarHidden = YES"]
    C -->|否| D["检查当前导航栈 hidesBottomBarWhenPushed"]
    D --> E{"从栈底到目标页之间存在设置隐藏的页面?"}
    E -->|是| H
    E -->|否| S["customBarHidden = NO"]
    H --> L["_layoutCustomBar 更新几何与安全区"]
    S --> L
    L --> T{"显示还是隐藏?"}
    T -->|显示| Show["transform = identity"]
    T -->|隐藏| Hide["transform = 向下平移自身高度"]
```

房间页是一个典型业务 owner：进入房间时登记隐藏，离开时释放自己的请求。由于转场可以取消，房间页还需要在 `transitionCoordinator` 的 completion 中判断最终可见页面——只有离开房间的转场被取消时才恢复请求，避免未完成的手势改变显隐状态。强制退出后回到首页时，则清空全部旧业务请求，再按当前导航栈重新计算。

## 六、转场协调：为什么自绘底栏必须显式注册动画

自绘底栏挂在 `UITabBarController.view` 上，而导航转场的 `containerView` 只包含页面内容，**自绘底栏位于导航转场容器之外**。这意味着：

- 如果没有显式把它注册进 transition coordinator，push/pop 动画期间底栏会保持静止；
- 交互式返回手势驱动 `UIPercentDrivenInteractiveTransition` 时，底栏不会跟随手势百分比移动，而是直接跳到终态。

解决方式是使用可以指定目标视图的 API：

```objc
[coordinator animateAlongsideTransitionInView:self.customTabBarView
                                     animation:^(id<UIViewControllerTransitionCoordinatorContext> context) {
    [weakSelf _refreshCustomBar];
} completion:^(id<UIViewControllerTransitionCoordinatorContext> context) {
    weakSelf.transitionNavigation = nil;
    weakSelf.transitionTarget = nil;
    [weakSelf _refreshCustomBar];
}];
```

同时，布局回调不能无条件重算显隐目标：pop 可能先修改导航栈并触发布局，之后才通知 `willShow`。如果在布局回调里直接按新栈计算，就会提前把底栏置为隐藏终态，破坏动画起点。因此转场存在 coordinator 时，布局和安全区变化走“仅更新几何”的路径，显隐状态只在动画块和 completion 中校准。

另一个要解决的问题是导航代理共存。项目原有的 `BaseNavigationController` 会在每次 push/setStack 时重设 delegate，而页面本身也可能设置代理来处理动画、交互和方向。新实现用 `CustomTabNavigationDelegate` 做一层代理：

- 持有页面原代理的弱引用，`willShow` / `didShow` 先显式转发给原代理；
- 其他可选代理方法通过 `respondsToSelector:` 和 `forwardingTargetForSelector:` 原样转发；
- 重新设置 delegate 时先把系统 delegate 清空再设回代理，刷新 UIKit 对可选方法的缓存。

```mermaid
sequenceDiagram
    participant N as CustomTabNavigationController
    participant P as CustomTabNavigationDelegate
    participant D as 页面原代理
    participant C as CustomTabBarController
    participant V as CustomTabBarView
    participant K as TransitionCoordinator

    N->>P: willShowViewController
    P->>D: 转发 willShow
    P->>C: tabWillShow
    C->>C: 记录 transitionNavigation 与 transitionTarget
    C->>V: 保持挂载 hidden = NO
    C->>K: animateAlongsideTransitionInView V
    K-->>V: 按交互进度驱动 transform 动画
    K-->>C: completion 完成或取消
    C->>C: 清除转场状态，读取真实导航栈
    C->>V: 重算 hidden、transform 与安全区补偿
```

## 七、安全区补偿：按实际遮挡做增量记账

原生底栏隐藏后，系统不会自动为自绘底栏保留底部空间，页面内容会直接延伸到自绘底栏下面。主控制器需要为当前选中页面补偿底部安全区，但这件事有几个容易踩的坑：

1. **不能改宿主自己的安全区**：否则底栏高度依赖安全区、安全区又依赖底栏高度，会形成反馈循环。
2. **不能每次布局直接累加**：多次布局、Tab 切换、显隐变化都会重复加上同一个数值。
3. **不能覆盖页面已有的 inset**：页面可能自己或由其他组件设置了 `additionalSafeAreaInsets`。

实现上采用“记录自己贡献、每次计算差额”的增量方式：

```objc
CGFloat previous = [[self.ownedBottomInsets objectForKey:child] doubleValue];
UIEdgeInsets insets = child.additionalSafeAreaInsets;
CGFloat owned = 0;
if (!self.customBarHidden && child == self.selectedViewController && child.isViewLoaded) {
    // 扣除本次已添加的补偿，得到系统和外部调用方实际提供的避让。
    CGFloat existing = MAX(0, child.view.safeAreaInsets.bottom - previous);
    CGPoint top = [child.view convertPoint:CGPointMake(0, barTop) fromView:self.view];
    CGFloat overlap = MAX(0, CGRectGetMaxY(child.view.bounds) - top.y);
    owned = MAX(0, overlap - existing);
}
if (fabs(owned - previous) > 0.01) {
    insets.bottom += owned - previous;
    [self.ownedBottomInsets setObject:@(owned) forKey:child];
    child.additionalSafeAreaInsets = insets;
}
```

流程如下：

```mermaid
flowchart TD
    A["选中页或底栏布局发生变化"] --> B["读取上次记录的 previous"]
    B --> C["existing 等于当前 safeAreaInsets.bottom 减去 previous"]
    C --> D["把底栏顶边坐标转换到子页面坐标系"]
    D --> E["overlap 等于子页面底部超出底栏顶边的遮挡量"]
    E --> F["owned 等于 max 0, overlap 减 existing"]
    F --> G{"owned 与 previous 差值是否超过 0.01"}
    G -->|否| Z["保持现状"]
    G -->|是| H["insets.bottom 加上 owned 减 previous"]
    H --> I["记录新的 owned 并写回 additionalSafeAreaInsets"]
```

这样设计的好处：

- 旧系统如果仍留有原生栏占位，`existing` 会把它扣掉，不会重复补偿；
- 外部对页面四边 `additionalSafeAreaInsets` 的修改都会被保留，只改自己贡献的 `bottom` 差额；
- 底栏隐藏、切换页面、动态配置移除导航控制器时，归还对应页面的自有贡献，不会留下空白条。

## 八、落地时值得检查的几个点

1. **不再有私有替换痕迹**：搜索确认没有对 `tabBar` 的 KVC 写入、没有重写 `tabBar` getter、没有遍历隐藏未知系统子视图。
2. **交互转场要显式指定 bottom bar 视图**：只调用 `animateAlongsideTransition:` 不会驱动导航容器之外的视图。
3. **系统选择入口都要同步**：`selectedIndex`、`selectedViewController` 和业务类型入口共用同一套同步流程，并用合并标记避免 UIKit 内部互调导致重复回调。
4. **布局回调区分“几何刷新”和“状态决定”**：转场中的布局只更新位置与安全区，避免抢跑改变动画起点。
5. **隐藏原因要分来源管理**：导航语义与业务 owner 请求独立计算；取消转场时按最终可见页面恢复业务请求。
6. **外观回归用旧实现做基线**：迁移绘制逻辑时保留同一套 `CustomTabBarItem` 和素材，用固定环境、固定配置对比常规外观、远程主题、null 回退三组渲染结果，确保只是架构变化而不是视觉变化。

## 总结

自定义底栏并不一定要“替换” `UITabBarController` 的 `tabBar`。更有生命力的做法是：

- **页面和导航栈交给 `UITabBarController`**，不重新实现容器；
- **原生底栏保留所有权、只用公开 API 隐藏**，避免和 UIKit 对抗；
- **自绘部分退化为普通视图**，只负责内容和点击上报；
- **控制器作为唯一协调者**，统一处理选中同步、显隐合并、转场动画、安全区补偿和配置变化。

本质上，这是把“偷梁换柱”变成“各司其职”：系统的归系统，绘制的归绘制，协调的归控制器。这样既保留了原有交互与外观，也能更平稳地面对后续的 UIKit 系统升级。
