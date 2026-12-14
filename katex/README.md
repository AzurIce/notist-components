#import "./lib.not" as katex;
# KaTeX Math

`lib.not` 定义数学函数：

```notist
fn math<C: Type = Inline>(text: String) -> C
where C == Inline || C == Block;
```

`text` 是不带外围 `$` 的 LaTeX 数学源码。`C` 是编译期 `Type` 参数，默认 `Inline`；`<Block>` 显式选择块级结果。`components/math.js` 默认导出 `HTMLElement` 类，由 HTML host 按规范包与函数身份自动发现并注册；组件使用 KaTeX 0.19.0 的浏览器 ESM、CSS 与字体资源，来自固定版本 CDN。

## 使用与输出选择

在项目的 `Notist.toml` 中添加依赖：

```toml
[dependencies]
katex = { git = "https://github.com/AzurIce/notist-components" }
```

在 Markdown 文档中使用 `#import "katex" as katex` 导入后可直接写 `#katex.math("x")`。要让内置 `math` 及 `$...$` 使用此实现，在 `Notist.toml` 中显式配置同签名替换：

```toml
[[extensions]]
kind = "replace"
imports = { katex = "katex" }
from = "notist.math"
to = "katex.math"
```

`import` 不自动启用映射。替换保留原语义身份、公式原文与源码范围，不转换数学方言；Typst 使用 Typst 数学语法，KaTeX 使用 LaTeX。

## Example

Pythagoras: #katex.math("x^2 + y^2 = z^2").

Builtin call: #katex.math("E = mc^2"). Direct call: #katex.math(r#"\frac{a}{b}"#).

块级公式显式选择输出类别：

#katex.math<Block>(r#"\sum_{i=1}^{n} i = \frac{n(n+1)}{2}"#)

另一个块级实例：

#katex.math<Block>(r#"\frac{a}{b}"#)

## 组件行为

模块延迟加载，同一模块实例共享加载任务。组件处理 `notist-text`、`notist-content` 属性更新与重连，过期任务不覆盖新内容；`notist-content` 为 `block` 时使用 KaTeX 的 `displayMode`。公式错误或依赖加载失败时保留原始公式文字并显示错误。输出包含 HTML 与 MathML，字体注册在文档与 shadow tree 中。

## 构建与预览

无需单独构建模块。在仓库根目录执行：

```sh
notist check katex/README.md
notist html katex/README.md --out-dir target/katex-demo
python3 -m http.server
```

通过 HTTP 打开 `/target/katex-demo/`。

首次呈现需要访问固定版本 CDN；离线分发时须提供本地依赖产物。与 [Typst Math](../typst/README.md) 切换时需注意数学方言，`replace` 不转换 LaTeX 与 Typst 语法。
