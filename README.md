# Claude Code 风 · 暖杏纸

Cherry Studio 自定义主题：暖橙主色、杏色纸底、衬线标题、细线分隔。
灵感来自 Claude Code 桌面端，但不是照搬——版式、字体、组件细节有大量自己的改动。

深色：

![深色预览](screenshots/dark.png)

浅色：

![浅色预览](screenshots/light.png)

## 安装

1. 打开 Cherry Studio → 设置 → 外观 → 自定义 CSS
2. 复制 [`claude_code.css`](claude_code.css) 的全部内容，粘贴保存
3. 深浅色跟随应用切换，无需分别设置

## 特性

**配色**

- 浅色：杏色纸底 `#f2c697` / 卡片 `#f9e1c6` / 主色 `#c25300`
- 深色：`#181715` 底 / `#252320` 卡片 / 主色 `#cc785c` / 输入框 `#231a14`

**字体**

- 英文与数字 Anthropic Sans（`size-adjust: 105%`），中文 Noto Serif CJK SC，标题 Anthropic Serif，代码 Anthropic Mono
- 字体本地优先（`local()`），本机没装时从 Anthropic 的 CDN 取
- 代码字体沿用「设置 → 外观 → 代码字体」里选的那款，没选才用 Anthropic Mono

**Markdown**

- 链接主色 + 主色下划线，引用上标同样走主色
- 引用块：左侧主色竖条 + 底色；浅色模式改卡片底 + 细边框
- 斜体 `em`：中文不倾斜，改主色加粗强调
- 删除线 `del/s`：去掉横线，用中性灰底块标记，字色同正文
- 一级标题左竖条 + 底线；二至六级标题右侧延伸线
- 表格细线网格、表头主色字；列表符号主色；`==高亮==` 暖橙底
- 代码块圆角 10px、等宽字体；行内代码暖橙字

**界面**

- 消息气泡圆角，用户消息浅底 + 细边
- 输入框 20px 圆角，聚焦主色描边（内圈 1px）
- 发送按钮圆形，停止按钮改小方块
- 顶部 Tab 栏、导航栏底部渐变消隐、侧栏列表行状态、滚动条细线

## 兼容性

- Cherry Studio 2.2.8 及以上
- 只覆盖语义变量（`--background`、`--primary` 等）和少量稳定钩子（`data-ui`、`data-*` 属性），不依赖内部哈希类名
- 若后续版本改动钩子，只会少几条增强，不影响整体

## 致谢

- 字体：[Anthropic](https://www.anthropic.com)（Sans / Serif / Mono）
- 浅色配色参考 [vitaly-vilix/orange](https://github.com/vitaly-vilix/orange) 的 Claude Code mod
- 部分版式借鉴 Typora Swiss 主题

## License

[MIT](LICENSE)
