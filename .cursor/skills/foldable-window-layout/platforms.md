# 窗口和折痕从哪来

只读当前项目那一节。取到的值交给默认窗口模型。折痕字段用 [reference.md](reference.md) 里的语义，库若只用机型名切换布局，不用那个库。

## React Native

窗口用 `useWindowDimensions` 或 `Dimensions` 的 `change` 事件里的 `window`。不要用 `screen`，也不要在模块加载时把宽高抄进常量。单位已经是密度无关像素。

左右安全区用安全区库的 left 和 right，分开减。折痕不是安全区的一项。

折痕从系统窗口信息来。Android 对应 `WindowInfoTracker` 的折叠特征：状态、方向、是否分隔、是否遮挡、边界。边界若是物理像素，除以密度后再用。iOS 只有系统给出铰链或分隔区域时才有缝，没有就当没有缝。

接入后在折叠屏模拟器上折叠再展开，确认宽高变了，而且 JS 没有整页重载。有的运行时只在配置变化时更新尺寸，折叠不一定发出那种变化；尺寸不更新就监听窗口布局变化，把新的窗口矩形送进同一套纯函数。

导航容器不要用窗口等级当 key。同一套路由状态，窄的时候堆叠，宽的时候并排。Activity 若会在折叠时重建，导航和表单要进能活过重建的状态；同时确认清单没有锁死方向。

文字缩放用窗口信息里的 `fontScale`。底栏和侧栏的标签允许换行。

父级里的栅格用 `onLayout` 得到的宽度。

## Flutter

窗口和安全区用当前视图的尺寸与 padding。iOS 水平 size class 向平台要；Android 没有这项就不传。折痕用视图上报的 fold / hinge，不写回全局 display features。第一帧之后和窗口变化时各取一次。

本仓库 `lib/core/layout/` 是 [reference.md](reference.md) 案例的实现。新页面沿用同一套窗口观察；栏宽和行宽仍按这个产品已经写下的决定，不要在这里另起一张表。

## Android（View 或 Compose）

窗口用当前 `WindowMetrics`，不用整屏 `DisplayMetrics`。折痕用 `FoldingFeature`。Material 的宽度等级可以当作默认模型的宽度部分，高度 compact 和折痕仍要单独看。配置变化会重建界面时，表单和滚动放进能活过重建的状态。

## iOS（UIKit 或 SwiftUI）

窗口用当前容器的尺寸，不用整屏。水平 size class 的 compact 走窄布局。安全区用当前视图的 insets。系统给出分隔区域才有折痕矩形。不用设备类型区分手机和平板。

## Web

用当前布局视口或应用窗口，不用 `screen.width`，也不用 User-Agent。没有水平 size class。浏览器提供视片段时，相邻段之间的间隔就是缝。栅格用容器宽度。断点变化时保持同一棵组件树。

## 桌面

用窗口客户区。没有铰链信息就当没有缝。拖动窗口时用同一模型重算。

## 未列出的技术

补一节，写明窗口、安全区、size class、折痕各自的 API，以及矩形的单位。不要改默认模型里的等级边界。
