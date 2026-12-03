# 生成和接入设计 token

项目已有 token 配置或生成管线时，优先从现有入口读取和更新。缺少统一入口时，可以从目标 CSS 目录或单个 CSS 文件自动生成初稿。

```bash
python3 /path/to/workspace-ui-refactor/scripts/build_tokens.py scan /path/to/project/src tokens.draft.json > tokens.sources.json
python3 /path/to/workspace-ui-refactor/scripts/build_tokens.py build tokens.draft.json tokens.css
```

扫描报告列出变量名、相对路径、行号、作用域和发现的值。草案采纳独立顶层 `:root` 中值一致的定义，保留变量名和 `var()` 引用。暗色模式、媒体条件及组件选择器中的定义留在原样式中，并在报告中列出。顶层 `:root` 出现多个不同值时，报告列出冲突，由项目的入口和层叠顺序确定生效值。带 `!important`、`url()` 或编译器无法表达的值需要按来源单独处理。

扫描限于 UTF-8 `.css` 源文件，跳过常见依赖和产物目录。扫描只采集自定义属性声明，保留现有命名。引用及局部样式继续通过项目运行时解析。若报告中 CSS 文件数为零或没有可采纳的变量，检查入口实际使用的内嵌 style、主题对象、Tailwind 配置、预处理器或原生资源。从真实控件的源码与计算样式整理有依据的初值，用下方的显式输入生成草案。启用生成文件前先核对主题、加载顺序和来源报告。

空项目默认生成空草案。需要探索起点时，对 `scan` 加 `--starter`，附加颜色、尺寸、间距、字号等示例。报告的 `exploratory_starter_tokens` 列出全部示例项，已发现的项目变量名称保留给原定义。

## 显式整理

1. 从目标界面的 CSS 变量、主题配置、通用组件和仍在复用的样式中查找现有值。记录采用的值、Var 名称、来源文件和使用场景，以便判断同名值的作用域。主题或状态切换由现有变量控制时，可在 primitive 中引用该变量。
2. 将选定的值和语义引用写入显式 JSON。沿用现有公共变量名时，从 JSON 键中省略 CSS 名称开头的两个连字符。按本次改动实际涉及的属性整理颜色、尺寸、间距、字体族、字号、字重、行高、透明度、圆角、图标尺寸和描边。
3. 初始化草案并编译。默认从显式项目输入初始化，无输入时得到空草案。需要一个探索起点时加 `--starter`，项目同名项优先，未指定的示例项会加入草案。初稿可以直接编辑，保留项目主题和需要继续兼容的命名。
4. 将生成的 CSS 接到项目已有的公共样式入口，组件使用对应语义变量。先检查变量定义和加载顺序，避免同一公共变量出现重复定义或自引用。有主题覆盖时，验证实际生效值以及使用该变量的页面和状态。项目已有可用的 token 管线时，可以在其现有输入格式下复用同样的整理方式。

## JSON 输入

```json
{
  "primitive": {
    "color-ink": "#172033",
    "color-canvas": "var(--existing-workspace-background)",
    "space-3": "12px",
    "font-size-2": "0.875rem",
    "icon-size-2": "1rem"
  },
  "semantic": {
    "color-text": "{color-ink}",
    "color-surface": "{color-canvas}",
    "space-panel": "{space-3}",
    "text-font-size": "{font-size-2}",
    "control-icon-size": "{icon-size-2}"
  }
}
```

两组映射共用 CSS 名称空间，键须以 ASCII 字母开头，后续可用字母、数字、下划线和连字符。Primitive 采用单行 CSS 值字符串，支持常用的 `var()`、`calc()` 和引号字符串。Semantic 使用 `{primitive-name}` 直接引用同一草案中的 primitive。编译器校验重复名称、声明边界和引用目标。浏览器负责具体属性对单位、格式和外部变量的解析。

## 命令

使用 Python 3.10 或更新版本。 [生成脚本](../scripts/build_tokens.py)

```bash
python3 /path/to/workspace-ui-refactor/scripts/build_tokens.py init tokens.draft.json --project scanned.json
python3 /path/to/workspace-ui-refactor/scripts/build_tokens.py build tokens.draft.json tokens.css
```

`init` 创建新文件，目标已有文件时会报错。`build` 校验通过后写入指定的 CSS，支持重建已有输出。相同输入生成相同字节，primitive 与 semantic 分组按名称排序。错误写到标准错误并返回非零退出码。
