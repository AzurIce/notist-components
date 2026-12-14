#import "./lib.not" as mermaid;
# Mermaid

`lib.not` 定义块级图形函数：

```notist
fn diagram(source: String, theme: String = "auto") -> Block;
```

`source` 是 Mermaid 图形源码。`theme` 支持 `auto`、`light`、`dark`；其他值按 `auto` 处理。`auto` 使用宿主的 `color-scheme`，宿主未明确明暗模式时跟随系统；`light` / `dark` 分别选择 Mermaid 的 `default` / `dark` 主题。页面与系统主题变化会重新绘图。`components/diagram/index.js` 默认导出 `HTMLElement` 类，由 HTML host 自动发现并按规范函数身份注册。

组件使用固定版本 Mermaid 11.12.0 的浏览器 ESM 模块，来自 CDN，首次呈现需要网络。它按参数更新重新绘图，支持重连，忽略过期任务，错误显示在组件内。模块串行绘制图形，避免共享 Mermaid 状态冲突。IR 只保存调用参数，图形内部 DOM 由组件生成。

组件使用 Mermaid 默认的标签模式，允许源码通过 `init` 或 frontmatter 配置 `htmlLabels`、布局、字体及 `forest` / `neutral` 等专属主题。HTML 标签使用 `foreignObject`，SVG 标签使用 `text` / `tspan`，不强制关闭任一种模式。

测量与最终图形位于同一个持久的 light DOM 容器，Shadow DOM 仅使用 `slot` 投影，不隔离图形的宿主 CSS。最终 SVG 保留 Mermaid 11.12 测量时的外层 `div`、身份与 `font-family`，避免改变父子选择器匹配或继承环境而裁剪。宿主样式可以影响图形；需要完全隔离样式的应用应另行选择独立的渲染环境。

绘图前按源码的有效配置请求字体并等待页面字体就绪；若富文本或 `classDef` 在绘图中首次请求其他字形，待字体就绪后重新布局一次，字体加载失败时使用浏览器回退。参数更新、重连与并发请求复用容器，过期任务不提交结果；`renderedSvg` 只在当前输入成功绘制后返回 SVG 元素，绘制中、失败或断开时返回 `null`。`securityLevel` 保持 `strict`，返回的 SVG 使用 Mermaid 的清洗结果。

## 使用

在项目的 `Notist.toml` 中添加依赖：

```toml
[dependencies]
mermaid = { git = "https://github.com/AzurIce/notist-components" }
```

在 Markdown 文档中使用 `#import "mermaid" as mermaid` 导入并调用 `#mermaid.diagram(...)`（`.not` 代码模块中使用 `import "mermaid" as mermaid;`）。

## Example

#mermaid.diagram("graph LR; A[Markup] --> B[IR]; B --> C[HTML]")

## 构建与预览

无需单独构建模块。在仓库根目录执行：

```sh
notist check mermaid/README.md
notist html mermaid/README.md --out-dir target/mermaid-demo
python3 -m http.server
```

通过 HTTP 打开 `/target/mermaid-demo/`。

## 验证

`tests/browser.cjs` 使用 Playwright 验证 HTML / SVG 两种标签、宿主样式与父子选择器干扰、长标签、subgraph、重连、`init` 指令、字体加载、换行、暗色主题、窄屏与错误恢复。通过 HTTP 服务仓库并在 `NODE_PATH` 上提供 Playwright 后，执行 `node mermaid/tests/browser.cjs`；`NOTIST_TEST_URL` 指定服务地址，`NOTIST_CHROMIUM` 可指定浏览器路径。
