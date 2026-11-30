# shadcn/ui 与状态图

## 搭建离线页面

用 shadcn/ui 的 New York v4 组件源码：条件选项用受控的单选 ToggleGroup，四个展开区用 Collapsible，画布工具栏用 Button 和 Tooltip。使用已有组件源码或在构建目录引入对应 registry 组件；将 React、React DOM、Radix 依赖、组件 CSS 和图标随页面打包，并保留所用依赖的许可。读者双击文件即可使用。生成的控件样式放在内联 guide.css 之前。

保留 body.guide、main.guide__page、header.guide__header、nav.guide__nav。详情根元素使用可隐藏的 #scene。条件组使用 .scene-options 和组件的 data-slot、data-state 属性；折叠区的触发器和内容分别用 .fold-trigger、.fold-content。工具栏用 .map-tools，工具及图标提供可访问名称。根据实际条件数设置 --choices，图内根据行数设置 --row-height、--diagram-height。避免复用示例的业务名称、字段和跳转地址。

## 一次选择驱动整个场景

- 每个场景维护一个有效的 branchKey。点 ToggleGroupItem、图节点、决策表条件或可选对照的某一侧，都选择同一份分支数据。忽略 ToggleGroup 重复点选产生的空值。用该数据渲染三帧、当前说明、高亮行和路径。切场景时重新确定有效的初始分支。
- 图、决策表和开工区用独立的 Collapsible 展开状态。点表行时先记录目标 key，同步选中分支并展开图。等展开内容挂载、可测量后，调用画布的 locate(node)，再清除待定位目标。普通切换条件时保留原来的焦点。
- 节点使用 button.board__route[data-branch] 和 aria-pressed；路径使用 .board__edges 内的 [data-wire] 和 .is-selected；决策表条件使用 button[data-route]，选中行用 aria-current。属性值对应同一分支键。svg 连线和所有节点一起置于 .board__diagram，外层是可聚焦的 .map-view。用真实拓扑绘制分叉和回路。
- 内联 assets/state-map.js。React 版使用 mountGuideCanvas(panel)，在包含 .map-tools 和 .map-view 的 DOM 已挂载后创建实例；组件卸载时调用 disconnect()。工具栏放 data-zoom="out"、output、data-zoom="in"、data-zoom="fit"；画布控制器已绑定这些按钮，每个按钮只绑定一次缩放行为。折叠内容按需卸载时重新挂载实例，或使用 forceMount 并按 data-state 隐藏。旧的 mountGuideBranches 仅供既有原生 details 页面使用。
- 短按节点可选择，拖拽后松手只平移，键盘能选节点并操作工具栏。表行定位时应能从已平移、已缩放或折叠状态恢复。验证应断开网络，用浏览器实际操作。
