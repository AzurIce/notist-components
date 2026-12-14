#import "./lib.not" as grammar;
# Grammar

`lib.not` 定义内容函数，`components/graph/index.js` 默认导出 Web Component。
`src/` 中的 `notist-grammar` Rust crate 解析 [Grammar Notation](https://github.com/AzurIce/notist/blob/main/docs/notation.md)，使用 `railroad` 生成 SVG；同一实现供原生 Rust 与 WASM 使用。

## 使用

在项目的 `Notist.toml` 中添加依赖：

```toml
[dependencies]
grammar = { git = "https://github.com/AzurIce/notist-components" }
```

在 Markdown 文档中使用 `#import "grammar" as grammar` 导入并调用 `#grammar.diagram(...)`（`.not` 代码模块中使用 `import "grammar" as grammar;`）。预构建的 WASM 产物随包包含在 `components/graph/wasm/` 中，消费方无需 Rust 工具链或网络 CDN 即可使用。

## Build and view

重新从 Rust 源码构建 WASM 时需要 `just`、`wasm32-unknown-unknown` Rust target，以及与 `Cargo.toml` 相同版本的 `wasm-bindgen-cli`（0.2.129）。

```sh
just --justfile grammar/justfile build
notist check grammar/README.md
notist html grammar/README.md --out-dir target/grammar-demo
python3 -m http.server
```

通过 HTTP 打开 `/target/grammar-demo/`。`NOTIST_WASM_BINDGEN` 可指定 `wasm-bindgen` 可执行文件。

## 函数签名

```notist
fn graph(source: String, rule: String = "", theme: String = "auto") -> Block;

fn diagram(source: String, rule: String = "", theme: String = "auto") -> Block {
    [
        #code_block("grammar", source)

        #graph(source, rule, theme)
    ]
}
```

`graph` 是纯渲染边界。`source` 为统一的匹配与结果构造规则文本，`rule` 缺省（`""`）渲染其中所有产生式，指定规则名则只绘制该条产生式。`theme` 默认 `"auto"`，跟随页面明暗（继承的 `color-scheme` 与系统偏好）；也可显式指定 `light`、`dark`、`rust`、`coal`、`navy`、`ayu`。图与错误保留在 Shadow DOM 中，参数更新会重新绘图，同一浏览器模块实例共享 WASM 初始化；错误包含一基行号、Unicode 字符列号。

`diagram` 是常用包装：先用内置 `code_block` 把 `source` 展示为宿主的普通代码块，再原样转发参数调用 `graph`。源码块由宿主渲染，复用宿主代码块的主题与工具栏，不依赖 WASM；组件初始化或绘图失败时源码仍在。

`code_block` 与 `graph` 是相邻的独立输出，源码不位于组件内部，也不通过 slot 挂载。直接修改 `graph` 的浏览器属性只会重新绘图，不会重写宿主已生成的源码块；需要同步更新源码与图时，由宿主重新求值并渲染 `diagram`。

## Example

规则引用可以点击跳转；有序选择的分支按编号尝试。源码与轨道图来自同一次 `grammar.diagram` 调用。

### Markup calls

#grammar.diagram(r#"""
syntax CodeCall(ctx) ->
  `#` name:Path args:Args(ctx) body:CallBody(ctx)?
  | `#` name:Path body:CallBody(ctx)
  | `#` body:CallBody(ctx);

syntax Path -> segment:IDENT (DOT segment:IDENT)*;

syntax Args(ctx) ->
  LPAREN Trivia* (Argument (Trivia* COMMA Trivia* Argument)* Trivia* COMMA?)?
  Trivia* RPAREN;

syntax Argument -> key:ArgKey COLON Trivia* value:Value | value:Value;
"""#, "", "rust")

### Code declarations

#grammar.diagram(r#"""
syntax FunctionDecl ->
  FN ^ Trivia* name:IDENT Trivia* parameters:ParameterList Trivia*
  mount:ChildrenDecl? Trivia* ARROW Trivia* result:TypeRef Trivia* SEMICOLON;

syntax ParameterList ->
  LPAREN Trivia*
  (parameter:Parameter (Trivia* COMMA Trivia* parameter:Parameter)*
   Trivia* COMMA?)?
  Trivia* RPAREN;

syntax Parameter ->
  name:IDENT Trivia*
  (QUESTION Trivia* COLON Trivia* ty:TypeRef
   | COLON Trivia* ty:TypeRef (Trivia* default:DefaultValue)?);

syntax ChildrenDecl ->
  LBRACKET Trivia* `children` Trivia* COLON Trivia* ty:TypeRef Trivia* RBRACKET;
"""#)

### Context and scanners

#grammar.diagram(r#"""
syntax Item(m, i, ctx) ->
  @{ column(cursor) === i }
  marker:TokenKind(m) WS
  let c = { column(cursor) }
  extent:probe ItemExtent(c; ctx)
  body:within(extent.end,
    ItemBody(ctx with block_indent=c, body_start=cursor));

syntax Table(ctx) ->
  @{ table_start(cursor, ctx) }
  header:scan TableLine(ctx)
  NL delimiter:scan TableLine(ctx)
  (!@{ block_end(cursor, ctx) } NL rows:scan TableLine(ctx))*;
"""#)

### Lexical rules

#grammar.diagram(r#"""
lex Whitespace -> [` ` U+0009]+;
lex Newline -> (U+000D U+000A) | U+000A | U+000D;
lex Digit -> [`0`-`9`];
lex Number -> Digit+ (`.` Digit+)?;
"""#)

### Select one rule

#grammar.diagram(r#"""
lex Digit -> [`0`-`9`];
lex Number -> Digit+ (`.` Digit+)?;
"""#, "Number", "dark")

### Match and construct

#grammar.diagram(r#"""
syntax Heading(ctx) ->
  marker:EQ WS body:InlineRun(ctx, always_true, None)
  => heading(level: size(marker))[lower(body)];

ast MD_Heading -> MD.Heading(level, body)
  => heading(level: level)[lower(body)];
"""#, "", "rust")

## Native API

```rust
use notist_grammar::{parse, render_source, RenderOptions};

let source = "syntax Path -> IDENT (DOT IDENT)*;";
let grammar = parse(source)?;
let svg = render_source(source, &RenderOptions::default())?;
```

`parse` 返回带 UTF-8 源码范围的 `Grammar` / `Rule` / `Expr`；`Rule.expression` 与可选 `Rule.result` 分别保存输入结构和结果结构。`render` 可直接消费该 AST。`render_source` 返回一条或多条独立 SVG，各自包含样式，可嵌入 HTML；选定 `rule` 时返回单条 SVG。

## Representation

基础记法采用 Rust Reference 的产生式、反引号原始终结符、Unicode、字符集合、补集、有序选择、贪婪重复、右开／闭合计数区间、命名重复次数、负前瞻、提交点、prose、说明与脚注。支持 `@root`；未写层级的产生式默认为 `syntax`，省略分号时下一行的声明或文件末尾结束当前规则。

Notist 扩展为 `lex` / `syntax` / `ast`、`=>` 结果构造、`name(args)[children]` 节点结构、`{…}` 纯计算、参数化引用、捕获、正前瞻、`@{ condition }`、`let x = { value }`、`within`、`scan` / `probe`、`ε` 和文法 `import`。完整定义见 Grammar Notation；文档中的具体规则显式写出层级和分号。

有序选择按编号标明 first match；计数循环注明总次数约束；前瞻、谓词、binding 与 probe 标记 zero-width；提交后的失败标记为 Broken。匹配轨道与结果结构在同一 SVG 中分区展示；构造节点以框标明名称和参数，结果不标为输入消费。轨道用于展示识别结构，解析决策仍以 Grammar Notation 的匹配契约为准。

规则实参、结果计算、边界表达式、谓词和绑定值保留源码而不求值。谓词与绑定值由花括号界定，不依赖行末或比较运算符猜测边界；内层括号配平，字符串与注释屏蔽界定符。调用参数由紧邻名称的圆括号界定；`Rule (E)` 则表示序列加分组。`import` 保存文档定位信息，不读文件；仅同一次绘制中的规则提供跳转。

`scanner`、`syntax algorithm`、`transform algorithm`、`shape`、`recover` 的算法块不作为产生式解析，也不绘制成轨道。名称解析、输入匹配、代码求值和 parser 生成不属于此包职责。

输入限制为 1 MiB、嵌套 64 层、表达式 4096 个；这些限制同时用于原生和 WASM。宽序列按节点折行；单个过宽节点可以横向滚动。

## Verification

```sh
cargo test --manifest-path grammar/Cargo.toml
```

`tests/browser.cjs` 验证静态页、WASM 资源复制、规则跳转、参数更新、重新挂载、错误恢复和 SVG 导出；运行前需导出 `target/grammar-demo` 并通过 HTTP 服务仓库，Playwright 须在 `NODE_PATH` 上可用。`NOTIST_TEST_URL` 可指定 HTTP 地址，`NOTIST_CHROMIUM` 可指定 Chromium 路径。
