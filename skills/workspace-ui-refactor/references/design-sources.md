# 工作台设计参考

项目约定和已确认的产品选择决定实现。厂商文档提供可比较的做法。涉及无障碍合规时，引用对应版本与级别的标准条款，并用实际界面核验。

## 官网与厂商示例

- 从各官网查看设计资源及当前版本。Primer 的预览入口本次可访问，日常查阅可用正式版。 [SAP Design System](https://www.sap.com/design-system) · [IBM Carbon](https://www.carbondesignsystem.com/) · [Atlassian Design](https://atlassian.design/) · [Primer 官网](https://primer.style/) · [Primer Getting started 预览](https://primer-docs-preview.github.com/product/getting-started/) · [Primer Getting started 正式版](https://primer.style/product/getting-started/)

- **SAP Fiori** 的 Dynamic Page 提供页头、内容区和页脚工具栏的结构。需要同时比较列表项与详情时，查 Flexible Column Layout，核对每个窗格的职责以及空间不足时的退化方式。适合文件清单与预览、树与详情。 [页面布局](https://www.sap.com/design-system/fiori-design-web/v1-154/page-types/floorplan-overview) · [Flexible Column Layout](https://www.sap.com/design-system/fiori-design-web/v1-154/page-types/page-layouts/flexible-column-layout)
- **IBM Carbon** 的数据表分别处理表头、工具栏和批量操作。用于连续浏览、筛选和成组处理记录，按名称、版本等要比较的字段决定宽度，并用长值检验。 [Carbon Data table](https://www.carbondesignsystem.com/building-blocks/core/components/data-table/specifications)
- **Atlassian Design System** 以有语义的令牌统一间距与颜色，同用途保持一致。用这一做法梳理页面留白、相邻区块和组件内部距离，实际步长与密度由项目现有规范和样例决定。 [Spacing](https://atlassian.design/foundations/spacing/) · [Design tokens](https://atlassian.design/foundations/tokens/design-tokens/)
- **GitHub Primer** 用 Header、Content、Pane、Footer 表达页面职责，并给出窄窗格下拆成独立页面、底部面板或上下堆叠的例子。根据面板是导航、必读详情还是可选元数据选择行为。 [Layout](https://primer.style/product/getting-started/foundations/layout/) · [PageLayout](https://primer.style/product/components/page-layout/)

## 定稿时按对象查阅

- **令牌与主题。** 参考 SAP Design Tokens 的基础值、语义和组件状态命名，再用 Horizon 与 Carbon Themes 对照同一语义在不同主题下的表现。例如把交互色写成语义令牌，逐个检查悬停、聚焦、选中状态随主题切换的表现。 [SAP Design Tokens](https://www.sap.com/design-system/fiori-design-web/v1-154/foundations/visual/design-tokens) · [SAP Fiori Horizon](https://www.sap.com/design-system/fiori-design-web/v1-154/foundations/visual/theming) · [Carbon Themes](https://www.carbondesignsystem.com/building-blocks/foundations/themes/overview)
- **字体。** 查 Carbon Typography 的字号、行高和字重层级，先用本项目实际字体验证标题、说明、表格正文及数字在同屏的辨识度。 [Carbon Typography](https://www.carbondesignsystem.com/building-blocks/foundations/typography/type-sets)
- **图标。** 查 Primer Octicons 的原始图形，在一组真实控件里比较常用动作的辨识度、线宽与图标尺寸。使用 Octicons 文件时核对仓库许可。 [Primer Octicons](https://primer.style/octicons/) · [Octicons 源码](https://github.com/primer/octicons)
- **组件与状态。** 查 Primer 的组件目录并比对形态和操作归属。设计空表、空搜索结果和数据不可用时，参考 Carbon Empty states，先说明当前情形，有可执行的下一步时把入口放在提示旁。 [Primer Components](https://primer.style/product/components/) · [Carbon Empty states](https://www.carbondesignsystem.com/building-blocks/core/patterns/empty-states)

## 独立资源与工具建议

| 选择点 | 依据与理由 | 原始资料 |
| --- | --- | --- |
| 图标 | 先查已有图标集。需要补齐时可用 Lucide，优先让常用动作的尺寸和线宽一致，图标按钮提供可访问名称。Lucide 使用 ISC，列出的 Feather 衍生图标适用 MIT，按条款保留声明。 | [Lucide 许可](https://lucide.dev/license) |
| 字体 | 在实际表格字号用中文长文件名、日期和完整数字比对。Inter 可用于拉丁文字与数字，思源黑体可覆盖中文。两者均为 OFL 1.1，内嵌或再分发时按各自许可保留声明，改名约束以许可原文为准。 | [Inter](https://github.com/rsms/inter) · [思源黑体许可](https://github.com/adobe-fonts/source-han-sans/blob/master/LICENSE.txt) |
| 主题 | 已有主题优先。若有采用成套主题的需求，可评估 Radix Themes 的颜色、外观和组件 API，因为它能统一跨组件主题值。MIT。 | [Radix Themes](https://github.com/radix-ui/themes) |
| 组件 | 自有样式下需要通用弹窗、菜单等交互基础时，可评估 Radix Primitives，按项目场景实测焦点返回、键盘、只读和禁用状态。MIT。 | [Radix Primitives](https://github.com/radix-ui/primitives) |
| 配色 | 用 Radix Colors 及其自定义配色工具按背景、表面、边框、交互状态、文字分配颜色。Radix Colors 为 MIT。数据图可用 ColorBrewer 选择顺序、发散或分类色板，按发布文件核对 Apache 2.0 声明。 | [Radix Colors](https://github.com/radix-ui/colors) · [色阶用途](https://www.radix-ui.com/colors/docs/palette-composition/understanding-the-scale) · [自定义配色工具](https://www.radix-ui.com/colors/docs/overview/custom-palettes) · [ColorBrewer 工具](https://colorbrewer2.org/) · [ColorBrewer 许可](https://github.com/axismaps/colorbrewer/blob/master/LICENCE.txt) |

配色时选可用真实内容检验的搭配。

- **中性色配单一主色。** 适合密集表格、编辑区和长时间使用的工作台。用中性色分开页面、表面和边框，用主色标出主要操作与选中位置，成功、警告、错误各自按语义处理。用 Radix 自定义配色工具试亮暗主题。 [Radix 自定义配色工具](https://www.radix-ui.com/colors/docs/overview/custom-palettes)
- **邻近色搭配。** 适合低风险的辅助分区或分析页面的一组非状态类别。以一种色相为主，邻近色只用在需要区分的次要区域，同时用明度、名称或形状辅助区分。用 Adobe Color 色轮试邻近色，并在实际背景下检查对比度。 [Adobe Color 色轮](https://color.adobe.com/create/color-wheel)
- **发散色板。** 适合有明确基准值的差异图，例如高于或低于计划。用明度表示偏离程度，并标明基准与数值。 [ColorBrewer](https://colorbrewer2.org/)

引用视觉示例时，图标、字体、代码、截图和品牌资产按实际使用的文件分别核对条款。

## 标准与实际选择

- **标准。** W3C WCAG 2.2 AA 的 1.4.3 规定普通文本至少 4.5:1，大文本至少 3:1。1.4.11 对适用的控件及状态识别所需视觉信息和图形对象要求与相邻颜色至少 3:1。按 1.4.1 检查风险、选中和差异是否还可通过文字、形状或其他可见线索识别。用 WebAIM Contrast Checker 核验实际前景与合成背景。 [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- **诊断。** 同一对象需要跨行比较时选表格，需要在任务中反复切换对象和详情时评估分栏。用真实长值检查每一栏的最小可用宽度，确认哪一区应该在窄窗格下移入单页或面板。 [Carbon Data table](https://www.carbondesignsystem.com/building-blocks/core/components/data-table/specifications) · [Primer Layout](https://primer.style/product/getting-started/foundations/layout/)
- **定稿。** 写清同级页面共用的外侧留白和区块间距，分别说明哪些编辑器或数据表确实需要自己的内部密度。用项目选定的字体、图标和颜色试排代表页面。 [Atlassian Spacing](https://atlassian.design/foundations/spacing/) · [Radix 色阶用途](https://www.radix-ui.com/colors/docs/palette-composition/understanding-the-scale)
- **实现和验收。** 在同一视口、展开和选中状态读取实际间距与滚动范围，核对菜单的键盘路径、状态的颜色对比和长文本的可见性。具体尺寸、颜色令牌和采用的依赖以该项目的确认结果为准。 [Primer PageLayout](https://primer.style/product/components/page-layout/) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
