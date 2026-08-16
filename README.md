# Document to HTML for Obsidian

把当前 Obsidian Markdown 笔记转换成更耐看的 HTML 学习与阅读页面。插件以原 Markdown 为源文件，预览、编辑和 AI 结果都在 Obsidian 内完成，不会默认改写原始笔记。

## 主要功能

- **常规预览**：不调用 AI，直接把 Markdown 渲染成完整 HTML。
- **轻度优化**：调用 DeepSeek，整理标题、段落、列表和阅读节奏。
- **教材精读样式**：以英文原句、中文翻译、重点词汇和解析为核心的双栏学习页面。
- **AI 精读**：只审校精读页面中缺失或不完整的内容，尽量避免重复生成。
- **单句 AI 长难句解析**：点击句子旁的 AI 按钮，按需生成结构解析、主干、语法成分和参考译文。
- **AI 连续提问**：从句末“问”按钮打开固定在右侧的对话框，支持围绕当前句子连续追问。
- **动态句子连线**：对话框与对应句子之间保持动态虚线连接；句子离开视口时，连接点可以把它滚回视线。
- **保存到本句**：把多轮问答压缩成不重复的“要点提示”，插入当前句子的译文下方。
- **本地缓存恢复**：AI 解析结果和已添加的知识点保存在本地插件数据中，关闭并重开预览时自动恢复，避免重复消耗 token。
- **从 Markdown 重新生成**：按原 Markdown 重新生成一次干净页面，不恢复 AI 附加内容，但保留本地缓存，方便稍后恢复。
- **HTML 编辑与导出**：支持在 Obsidian 内编辑当前 HTML，并导出独立 HTML 或 PDF。
- 支持 Obsidian 内链、Markdown 链接、图片、视频、音频、表格、代码块和 callout。

## 效果预览

### 常规预览

不调用 AI，直接把当前 Markdown 渲染成更清晰的 HTML 文章版式。

![快速预览](assets/screenshots/quick-preview.jpg)

### AI 预览

轻度优化和 AI 精读会在保留原文核心内容的前提下，改善层次、版式和学习信息。

![AI 润色预览](assets/screenshots/ai-polish-preview.jpg)

![AI 精读预览](assets/screenshots/ai-webify-preview.jpg)

### AI 连续提问

句末“问”按钮会在右侧打开对话框。输入问题后可以连续追问，回答从第一行开始显示；对话框会通过动态连接线与当前句子保持关联。

![句末连续提问按钮](assets/screenshots/ai-chat-button.jpg)

![连续提问输入框](assets/screenshots/ai-chat-input.jpg)

![连续提问回答](assets/screenshots/ai-chat-answer.jpg)

点击“保存到本句”后，系统会把问答精简总结为“要点提示”，直接放到当前句子的译文下面。

![保存为本句要点提示](assets/screenshots/ai-chat-key-points.jpg)

## 安装

### 手动安装

1. 下载或克隆本仓库。
2. 把整个文件夹放到 Obsidian vault：

   ```text
   .obsidian/plugins/beautiful-html-preview/
   ```

3. 确保目录中至少包含：

   ```text
   main.js
   manifest.json
   styles.css
   ```

4. 重启 Obsidian，或在设置中刷新第三方插件。
5. 在 `设置 -> 第三方插件` 中启用 `Document to HTML`。

## 使用方式

打开任意 Markdown 笔记后，可以：

- 点击左侧 ribbon 的 `Document to HTML` 图标。
- 或在命令面板中运行以下命令：
  - `Document to HTML: Normal preview`
  - `Document to HTML: Light polish (requires API Key)`
  - `Document to HTML: Study layout`
  - `Document to HTML: AI reading (requires API Key)`
  - `Document to HTML: Export current HTML`

预览页顶部提供：

- `常规预览`
- `轻度优化`
- `教材精读样式`
- `AI 精读`
- `从 Markdown 重新生成`
- `编辑 HTML`
- `导出 HTML`

## AI 设置

普通预览和教材精读样式不需要 API Key。轻度优化、AI 精读、单句解析和连续提问需要在插件设置中填写：

- DeepSeek API Key
- Base URL
- 模型名
- 最大输出 tokens
- 轻度优化提示词
- AI 精读提示词
- 单句 AI 长难句解析提示词
- AI 连续提问 System Prompt

连续提问的默认身份是“资深英语语法老师”，会结合当前句子、已有解析和本轮问答历史回答词汇用法、短语搭配、句子结构及背景知识问题。

## 本地数据与安全

真实 API Key 和 AI 缓存只保存在本地 Obsidian 插件数据文件：

```text
.obsidian/plugins/beautiful-html-preview/data.json
```

本仓库不包含 `data.json`，也不应把它提交到 GitHub。仓库中的 `data.example.json` 只用于说明配置字段，不包含真实密钥。

本地缓存与 Markdown 内容哈希关联。如果原 Markdown 发生变化，旧的 AI 附加内容不会自动错误地挂到新内容上；缓存仍会保留，用户可以按需重新生成或重新提问。

## 开发

这是一个无需构建步骤的轻量级 Obsidian 插件，核心文件是：

- `main.js`
- `manifest.json`
- `styles.css`

修改后可以直接复制到 vault 的插件目录中测试：

```text
.obsidian/plugins/beautiful-html-preview/
```

## 许可证

MIT
