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
- 一级标题左竖条 + 底线；二至六级标题右侧延伸线（含行内元素的标题照样横排有线）
- 表格细线网格、表头主色字；列表符号主色；`==高亮==` 暖橙底
- 代码块圆角 10px、等宽字体；行内代码暖橙字

**助手消息**

- 正文 16px；推理内容、思考摘要、工具调用详情正文统一 14px，颜色降一档到 `--muted-foreground`
- 过程区折叠行间距收紧，过程里的正文段落保留上下 6px 呼吸空间
- 右侧消息定位刻度条、消息大纲圆点改用 `--muted-foreground`，深浅色下都看得清；刻度按物理像素对齐，粗细一致
- 极简模式用户气泡保持深色半透明底 + 浅色字，引用上标 / 链接走主色，24px 圆角

**界面**

- 消息气泡圆角，用户消息浅底 + 细边
- 输入框 20px 圆角，聚焦主色描边（内圈 1px）
- 发送按钮圆形，停止按钮改小方块
- 顶部 Tab 栏、导航栏底部渐变消隐、侧栏列表行状态、滚动条细线；浅色顶栏统一为侧栏奶油色系

## 兼容性

- Cherry Studio 2.2.x（所有钩子已在 2.2.12 上逐条核对）
- 只覆盖语义变量（`--background`、`--primary` 等）和少量稳定钩子（`data-ui`、`data-*` 属性），不依赖内部哈希类名
- Cherry 2.2.12 起 `body` 也会带 `.dark` 类并自带同名变量，主题的深浅色变量因此同时挂在 `html` 和 `body` 上
- 若后续版本改动钩子，只会少几条增强，不影响整体

## 更新日志

### v2.0.1

- 适配 Cherry Studio 2.2.12 极简模式
  - 修复深色极简模式下用户消息变成“一坨白”：强调气泡恢复半透明浅底 + 浅色字，派生变量用回深色值，保留 24px 圆角
  - 修复极简模式下引用上标 / 链接变蓝：强调气泡上的 `--link` / `--primary` 拉回主色 `#cc785c`
- 浅色顶栏配色统一：Tab 栏取侧栏色略向正文过渡，内容顶面直接用侧栏奶油色，去掉发灰的浅色“刘海”
- 消息定位刻度条粗细统一：高度对齐 3 个物理像素（175% 缩放下 1.7143px），消除抗锯齿造成的粗一条细一条

### v2.0

- 适配 Cherry Studio 2.2.12
  - 深浅色变量补挂到 `body`，修复 2.2.12 的 `body.dark` 把 `--chat-user`、`--code-block`、`--ring` 等变量盖回默认值的问题
  - 工具调用详情钩子由 `chat.external-tool-details` 迁移到 `chat.generic-tool-details` / `chat.expanded-tool-response-content`
  - 移除 2.2.12 已不存在的 `data-agent-details-inline` 钩子；过程区正文块间距规则不再依赖 `.text-foreground`
- 过程区折叠行间距收紧，过程正文保留上下 6px 呼吸空间
- 推理内容 / 思考摘要 / 工具详情正文统一 14px、`--muted-foreground`
- 右侧消息定位刻度条与消息大纲圆点改用 `--muted-foreground`，深浅色都可见
- 重整 `claude_code.css`：按 12 个分区重排、合并重复规则、统一注释格式

## 致谢

- 字体：[Anthropic](https://www.anthropic.com)（Sans / Serif / Mono）
- 浅色配色参考 [vitaly-vilix/orange](https://github.com/vitaly-vilix/orange) 的 Claude Code mod
- 部分版式借鉴 Typora Swiss 主题

## License

[MIT](LICENSE)
