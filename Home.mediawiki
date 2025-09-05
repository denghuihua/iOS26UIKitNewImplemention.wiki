Welcome to the iOS26UIKitNewImplemention wiki!
[iOS 26 全新设计系统代码实现.pdf](https://github.com/user-attachments/files/22167494/iOS.26.pdf)
一、目标：
更新您的 UIKit 应用程序，以充分利用新版Liquid Glass设计系统。
二、内容摘要
1、标签视图 (Tab views) 和分割视图 (Split views) 现在浮于内容之上。
2、导航栏 (Navigation bars) 和工具栏 (Toolbars) 的新外观和行为，它们现在是透明的，包含 Liquid Glass 按钮，并为你的内容提供更多空间。
3、Presentations新更新，包括更新的缩放过渡 (zoom transition)，以及警示框 (Alerts) 和操作菜单 (Action Sheets) 的新行为。
4、Search experience如何更新，为搜索栏 (Search bar) 定位提供了更多选项。
5、控件 (Controls)，如按钮 (Buttons)、开关 (Switches) 和滑块 (Sliders)，
6、自定义 UI 元素中采用 Liquid Glass 的外观和感觉。
三、主要内容
1、标签视图 (Tab views) 和分割视图 (Split views) 
1.1 tabController收起

采用新设计后，iPhone 上的标签栏浮于内容之上，并且可以配置为在滚动时最小化，将焦点保持在你的内容上。
要允许标签栏在滚动时最小化，请将 tabBarMinimizeBehavior设置为所需的方向（例如 .onScrollDown）。
当向相反方向滚动时，标签栏会重新展开。

详细流程，见视频 (或demo演示)
代码：
// Minimize tab bar on scroll
tabBarController.tabBarMinimizeBehavior = .onScrollDown
1.2 tabbar bottomAccessory(Accessory 附件)
1.2.1 tabbar 附件
在标签栏上方，你可以有一个附件视图 (Accessory view)，例如音乐应用中的迷你播放器 (Mini player)。UITabBarController在标签栏上方显示 accessoryView，并匹配其外观。
当标签栏最小化时，附件视图会向下动画以与标签栏内联显示。


// Add a bottom accessory

let nowPlayingView = NowPlayingView()
let accessory = UITabAccessory(contentView: nowPlayingView)
tabBarController.bottomAccessory = accessory
1.2.2 tabbar 附件最小化
当附件与标签栏内联时，可用于显示的空间较少。在这里，音乐应用通过隐藏迷你播放器中的部分媒体控件来适应减少的空间。
要调整附件视图，请注册观察 tabAccessoryEnvironment特征 (trait) 的变化。检查附件视图是否与标签栏内联，并在需要时更新视图。
你也可以使用 updateProperties方法，通过自动特征跟踪 (automatic trait tracking) 行为来更新你的附件视图。


// 方案一：Update the accessory with the trait
registerForTraitChanges([UITraitTabAccessoryEnvironment.self]) { (view: MiniPlayerView, _) in
    let isInline = view.traitCollection.tabAccessoryEnvironment == .inline
    view.updatePlayerAppearance(inline: isInline)
}
// 方案二：Automatic trait tracking with updateProperties()
override func updateProperties() {
    super.updateProperties()
    let isInline = traitCollection.tabAccessoryEnvironment == .inline
    updatePlayerAppearance(inline: isInline)
}
2、navigation and toolbars
2.1 自动分组navigationItem
在 iOS 26 中，导航栏和工具栏也采用了新的玻璃外观并浮于内容之上。当你指定工具栏 (toolbar) 或导航栏按钮 (navigation barButton) 项时，系统会自动将它们分成视觉上的项目组 (groups of items)。每个组共享一个玻璃背景 (glass background)。

默认情况下，使用图像的栏按钮项 (bar button items) 与其他图像按钮共享背景。具有多个项目的按钮组也共享它们的背景。
文本按钮 (Text buttons)、系统 “Done” 和 “Close” 按钮，以及突出样式按钮 (prominent style buttons) 拥有独立的玻璃背景。此示例展示了这些规则的实际效果：开头的 “Select” 按钮和结尾的 “Done” 按钮不与中间的 4 个图像按钮共享玻璃背景。
要设置导航栏 (navigationBar)，直接将所有 BarButtonItems分配给 navigationItem的 rightBarButtonItems。这会获得我前面描述的默认系统行为。

2.2 单独分组navigationItem
要进一步将项目分成单独的组，请使用一个固定间距项 (fixedSpace item)。在这个例子中，我想分隔 “Share” 按钮，因此我在共享和信息按钮之间插入一个 fixedSpace。


// Custom grouping
navigationItem.rightBarButtonItems = [
    doneButton,
    flagButton,
    folderButton,
    infoButton,
    .fixedSpace(0),
    shareButton,
    selectButton
]
2.3  navigationItem设置前景色
按钮默认使用 labelColor以提高可读性。如果需要颜色来传达有关操作的信息，可以指定不同的 tintColor。
例如，这里我将更新标记按钮 (flag button) 以使用 systemOrange作为 tintColor。只有标记符号会被着色。
要为按钮背景着色，请将样式 (style) 设置为 prominent。

let flagButton = UIBarButtonItem(image: UIImage(systemName: "flag.fill"))
flagButton.tintColor = .systemOrange
flagButton.style = .prominent
2.3  barButtonItem 均分工具栏
以前，你可能使用灵活间距 (flexible spaces) 来均匀分布工具栏中的项目。在 Liquid Glass 中，默认情况下，每个 flexibleSpace项都会分隔项目之间的背景。要均匀分布项目并将它们分组在单个背景中，请使用将 hidesSharedBackground设置为 false的 flexible spaces。


// Toolbar with evenly distributed items, grouped in a single background.
let flexibleSpace = UIBarButtonItem.flexibleSpace()
flexibleSpace.hidesSharedBackground = false

toolbarItems = [
   .init(image: UIImage(systemName: "location")),
   flexibleSpace,
   .init(image: UIImage(systemName: "number")),
   flexibleSpace,
   .init(image: UIImage(systemName: "camera")),
   flexibleSpace,
   .init(image: UIImage(systemName: "trash")),
]
2.4  navigation title
在 iOS 26 中，UINavigationItem提供了对导航栏中标题 (title) 和大标题 (large title) 区域的更多控制。
这包括在标题下方呈现新副标题 (subtitle) 的添加。
大标题现在放置在内容滚动视图 (content scroll view) 的顶部，并在栏下方随内容滚动。要保持大标题可见，请将滚动视图完全扩展到导航栏下方。
在此示例中，邮件应用将搜索字段放置在工具栏中，并使用新的副标题 API 在导航栏中显示未读邮件数量。过滤邮件时，邮件应用在大标题下方的按钮中显示当前过滤器。该按钮被设置为 navigationItem上的 largeSubtitleView，出现在导航栏的大标题下方。


使用属性字符串 (attributed strings) 对标题和副标题进行细粒度调整。指定自定义视图 (custom views) 以添加交互元素。

作为 iOS 26 新设计系统的一部分，栏背景 (bar background) 现在默认是透明的。移除导航栏和工具栏中的任何背景自定义 (background customization)。使用 UIBarAppearance或 backgroundColor会干扰玻璃外观。
栏按钮使用玻璃背景。使用布局边距 (layout margins) 来布局你的 customView内容，以获得正确的间距。
导航栏或工具栏下方的所有滚动视图会自动应用一种视觉处理 (visual treatment)。这确保了在栏中重叠内容的可读性。这称为边缘效果 (edge effect)。（见视频）
这种新的边缘效果不仅适用于系统栏 (system bars)。你也可以将其用于覆盖滚动视图边缘的自定义容器视图 (custom containers of views)！此示例显示了两个覆盖在滚动视图底部边缘的按钮。要在此按钮堆栈 (buttonsContainerView) 后面插入边缘效果，请创建一个 ScrollEdgeElementContainerInteraction，分配 contentScrollView和边缘 (edge)，然后将其添加到 buttonsContainerView。


// Edge effect’s custom container

let interaction = UIScrollEdgeElementContainerInteraction()
interaction.scrollView = contentScrollView
interaction.edge = .bottom

buttonsContainerView.addInteraction(interaction)
对于具有许多浮动元素的更密集 UI，可以在滚动视图的任何边缘选择硬边缘样式 (hard edge style)。它的外观与 iOS 18 中的标准栏背景类似。通过将边缘效果 (edge effect) 的样式 (style) 设置为 .hard来启用它。

// Hard edge effect style

scrollView.topEdgeEffect.style = .hard
呈现方式​
（1）iOS 18 引入了始终可交互 (always-interactive)、可中断的缩放过渡 (interruptible zoom transition)。iOS 26 为标准导航滑动过渡 (navigation slide transition) 带来了同样的流畅性。
在这里，我使用的是备忘录应用。我可以打开一个备忘录，应用在过渡期间保持响应。如果我选错了备忘录，我可以立即滑动返回，或者在过渡仍在进行时就开始滚动。同样，我可以立即多次点击返回按钮以更快地返回更远的层级。
这很棒，因为人们可以随时与你的应用交互。但当然，这也意味着你的应用需要随时准备好交互。要了解如何正确处理可中断过渡，请查看视频 “Enhance your UI animations and transitions”。
我现在也可以在内容区域 (content area) 内的任何位置滑动返回，而不仅仅是前导边缘 (leading edge)。新的内容返回滑动手势 (content backswipe gesture) 会自动检查其他竞争交互 (competing interactions)。（见视频）
例如，滑动操作 (Swipe actions) 会阻止内容返回滑动。然而，非交互区域 (non-interactive areas) 会允许它。
要在内容返回滑动中获得优先级，自定义手势 (custom gestures) 需要在 interactiveContentPopGestureRecognizer上设置失败要求 (failure requirements)。
（2）新设计也延伸到了呈现方式，包括新的动态缩放过渡 (dynamic zoom transition)。当呈现方式（如菜单 (Menu) 或弹出框 (Popover)）源自玻璃按钮时，该按钮会变形为覆盖层 (overlay)。这在整个动画过程中保持了来源 (source) 和呈现内容之间的视觉连续性。



菜单会自动获得此行为。当弹出框的来源是 barButtonItem时，它们也会获得这种新动画。（见菜单转场视频）
// Morph popover from its source button

viewController.popoverPresentationController?.sourceItem = barButtonItem
表单 (Sheets) 可以通过使用更新的缩放过渡 (Zoom Transition) 来采用此效果。在呈现的视图控制器 (presented viewController) 上将首选过渡 (preferred transition) 设置为 .zoom，并在闭包 (closure) 中返回来源的 barButtonItem。
viewController.preferredTransition = .zoom { _ in 
     folderBarButtonItem
}
表单在 iOS 26 中有更新的设计。它们从较小高度到较大高度自适应外观 (adapt their appearance)。要利用其新的玻璃外观，请移除任何自定义背景。

iPad 上的操作菜单 (ActionSheets) 锚定 (anchored) 到它们的来源视图 (source views)。从 iOS 26 开始，它们在 iPhone 上的行为相同，直接出现在发起视图 (originating view) 上方。
在警示控制器 (alertController) 上，无论显示在哪个设备上，请确保在 popoverPresentationController上设置 sourceItem或 sourceView。分配来源视图 (source view) 会自动将新过渡也应用到操作菜单！


alertController.popoverPresentationController?.sourceItem = barButtonItem
内联 (inline) 呈现的操作菜单没有取消按钮 (cancel button)，因为点击其他任何地方就隐含了取消操作 (cancel action)。如果你没有指定来源 (source)，操作菜单将居中显示，并且你将有一个取消按钮。
搜索​
iOS 26 提供了新的、更集成的搜索体验 (search experience)，让你可以将搜索字段 (search field) 放置在最适合你应用需求的位置。
在 iPhone 上，搜索栏 (Search bar) 自动移动到工具栏 (toolbar)，这使得搜索字段易于访问。如果你已经有工具栏，请包含一个 searchBarPlacementBarButtonItem以及其他栏按钮 (bar buttons)。这将精确地定位搜索 (search)。它将显示为扩展字段 (expanded field) 或工具栏按钮 (toolbar button)，具体取决于可用空间。
toolbarItems = [
    navigationItem.searchBarPlacementBarButtonItem,
    .flexibleSpace(),
    addButton
]

点击搜索按钮，变为输入框

如果点击搜索按钮，自动开启键盘，需要进行如下代码设置

要在视图 (views) 之间切换时保持搜索可用，请使用 UITabBarController。它现在可以在尾部 (trailing) 包含一个独立的搜索标签页 (distinct tab for Search)。点击时，搜索按钮会扩展成一个搜索字段 (search field)，其他按钮会折叠。这个搜索标签视图 (search tabView) 是放置搜索建议 (search suggestions) 的好地方。默认情况下，可以选择这些建议中的一个，或者点击搜索字段(search field)开始搜索。
// Activate the search field when search bar is tapped
searchTab.automaticallyActivatesSearch = true
要在点击搜索标签页 (search tabView)时自动激活 (activate) 搜索(search field)，请在该标签页上将 automaticallyActivateSearch设置为 true。
对于专用的搜索视图 (dedicated search views)，考虑将搜索作为侧边栏或标签栏中的一个部分 (section)。搜索栏可以集成在导航栏的尾部边缘 (trailing edge)、堆叠放置 (stacked)，或者在 iPad 常规宽度 (regular width) 中居中放置 (centered)。要将搜索栏居中，请使用 .integratedCentered作为 preferredSearchBarPlacement。当标签栏可见时，搜索栏放置在它的下方。
​控件​
现在我将讨论控件的更新外观。
iOS 上的控件 (Controls) 进行了重新设计，具有新的外观和感觉，同时保持完全熟悉。像 UISwitch这样的控件尺寸略有更新。请检查你的布局是否设置为适应尺寸更新。

控件滑块 (Control thumbs)，如开关 (Switch) 和分段控件 (SegmentedControl) 上的滑块，在交互时自动具有新的 Liquid Glass 外观。（见视频）
1.buttons
除了现有的按钮样式 (button styles)，UIButtonConfiguration还提供了两种新的玻璃外观 (glass appearances)。使用 .glass()配置 (configuration) 来获得标准玻璃 (standard glass)。使用 .prominentGlass()来获得用你应用的 tintColor着色的玻璃 (tinted glass)。

2.Sliders
对于滑块 (Sliders)，除了滑块 (thumb) 上的 Liquid Glass 效果外，它们在移动时现在还会保持动量 (preserve momentum) 和拉伸 (stretch)。（见demo）
在 iOS 26 上，滑块现在通过 TrackConfiguration支持刻度标记 (tick marks)。此配置用于设置滑块的外观和行为。例如，要将此速度滑块限制为仅 5 个值，请设置一个 TrackConfiguration，其中 allowsTickValuesOnly为 true并有 5 个刻度标记 (tick marks)。

滑块还可以配置为使用一个中性值 (neutral value)，将滑块填充 (slider fill) 锚定在轨道 (track) 上的任何位置，而不仅仅是最小端 (minimum end)。这让滑块填充显示所选值与中性值之间的差异。在此示例中，滑块填充显示选择了高于默认值的速度。

当非交互时，滑块也可以采用无滑块样式 (thumbless style)，看起来像进度条 (progress bar)。这对于媒体播放 (media playback) 非常有用，可以在媒体播放时避免因大滑块而分散注意力。

这些是系统控件已采用 Liquid Glass 的地方。对于你的特殊用例，UIKit 也提供了 API 来采用新的 Liquid Glass 外观和感觉。
​3. 在你的自定义 UI 中使用 Liquid Glass​
在你的 UI 中使用 Liquid Glass 时，牢记 Liquid Glass 的设计意图至关重要 (crucial)。Liquid Glass 与其他视觉效果（如 UIBlurEffect）不同。因此，它有特定的适用位置。
Liquid Glass 被设计成一个交互层 (interactive layer)。它浮在你的内容之上，就在你的指尖下方，并提供用户触摸的主要控件。因此，请将 Liquid Glass 限制在你应用中最重要的元素上。在可能的情况下，使用系统视图 (system views) 和控件 (controls) 以获得最佳体验。
地图应用 (Maps) 为浮在地图 (map) 上方的自定义按钮使用了 Liquid Glass。它们作为独立的控制层 (distinct control layer) 感觉很自然。这使它们成为使用玻璃效果 (glass effect) 实现浮动错觉 (floating illusion) 的理想候选者。当表单 (sheet) 展开时，地图应用移除了这些按钮。这可以防止玻璃元素 (glass elements) 相互重叠，并保持单一浮动玻璃层 (single floating layer of glass) 的错觉完好无损。


要在自定义视图 (custom views) 中使用玻璃效果，请创建一个 UIVisualEffectView，创建一个新的 UIGlassEffect，在一个动画块 (animation block) 中设置 effect属性。玻璃 (Glass) 使用特殊的具象化动画 (materialize animation) 出现。

默认情况下，玻璃是胶囊形状 (capsule shape)。要自定义形状，请使用新的 cornerConfigurationAPI。
玻璃有深色 (dark) 和浅色 (light) 外观。它适应选定的用户界面风格 (userInterfaceStyle)。当将玻璃添加到现有的玻璃容器 (glass container) 时，它会自动适应其外观。
要使圆角 (corners) 自动适应其容器 (container)，请使用 .containerRelative cornerConfiguration。当视图移动到更靠近容器角落时，其圆角半径 (corner radius) 会自动调整。当移动得更远时，圆角半径减小，以自动保持同心性 (concentricity)。（见视频）demo未实现，找不到 .containerRelative属性


补充：containerRelative 在UICornerConfiguration没有找到此属性

玻璃根据其尺寸 (size) 调整外观 (adapts the appearance)。较大的尺寸更不透明 (opaque)。较小的尺寸更清晰 (clearer)，并自动在浅色和深色模式 (light and dark mode) 之间切换，以增加对比度 (contrast)。
要添加内容，如标签 (labels) 和图像 (images)，请使用 visualEffectView的 contentView。标签根据其 textColor自动变为生动 (vibrant)。这确保了在各种背景 (backgrounds) 下的可读性 (legibility)。
根据后面的颜色 (colors behind)，玻璃及其内容在使用动态颜色 (dynamic colors) 时会自动切换到浅色或深色模式 (light or dark mode)。（见视频）
要突出显示突出视图 (prominent views)，在玻璃上设置 .tintColor，并将其与任何其他玻璃属性一起动画化 (animate)。同时在此处动画化内容的更改，例如 textColor。


要在玻璃上使用自定义色调 (custom tint color)，请创建一个新的 UIGlassEffect，分配一个自定义的 tintColor，并将 effect属性动画化为新的 UIGlassEffect。着色的玻璃颜色 (Tinted glass color) 会自动适应为生动版本 (vibrant version)。

要移除玻璃上的内容 (remove content)，将内容的 alpha属性动画化为零。

交互式系统元素 (Interactive system elements)，如按钮，会对用户交互 (user interactions) 做出反应。点击按钮时，它会缩放 (scales) 和弹跳 (bounces)。要在自定义视图 (custom views) 中获得相同类型的交互性 (interactivity)，请在 glassEffect上将 isInteractive设置为 true。

最后，当你不再需要屏幕上的玻璃时，通过将 effect属性设置为 nil来动画化移除它。始终优先设置 effect属性而不是 alpha属性，以确保玻璃以适当的动画去具象化 (dematerializes) 或具象化 (materializes)。

在这些示例中，只有一个视图使用了 Liquid Glass。当多个元素交互时，玻璃具有额外的内置行为 (built-in behavior)。Liquid Glass 可以在不同形状 (shapes) 之间无缝融合 (seamlessly blend)。
要动态合并玻璃视图 (dynamically merge glass views)，请使用 UIGlassContainerEffect，配置一个 UIVisualEffectView，创建你的玻璃视图，并将它们作为子视图 (subviews) 添加到容器的 contentView中。只要它们之间有空间 (space)，它们就显示为两个独立的视图。只有当它们靠得更近时，它们才开始像小水滴 (small droplets of water) 一样融合。

要控制它们开始相互影响的距离 (distance)，请在 UIGlassContainerEffect上使用 spacing属性。当动画到重叠的框架 (overlapping frame) 时，玻璃视图会组合成单一形状 (single shape)。



要将玻璃拆分成多个元素 (split glass into multiple elements)，首先，将它们无动画地添加到同一位置 (same position)。然后，将它们一起动画移出！


见视频
UIGlassContainerEffect不仅仅支持动画 (enabling animations)。它强制执行统一适应 (uniform adaptation)！玻璃动态适应其背景 (dynamically adapts to its background)，但仍获得一致的外观 (consistent appearance)。
