# Beautiful HTML Preview for Obsidian

把当前 Obsidian Markdown 笔记一键转换成更耐看的 HTML 预览。插件提供三档预览：

- **快速预览**：不调用 AI，直接把当前 Markdown 渲染成美观 HTML。
- **AI 润色预览**：调用 DeepSeek 或火山引擎，对原文做文字润色和结构优化，再预览。
- **AI 网页化预览**：把笔记整理成更像网页文章的布局，支持 Hero、导航、卡片、步骤、重点面板、FAQ、图片/视频按上下文嵌入。

> 插件仍以 Markdown 为源文件。预览只在 Obsidian 内临时显示，不会改写原始笔记。

## 效果预览

### AI 润色预览

![AI 润色预览](assets/screenshots/ai-polish-preview.jpg)

### AI 网页化预览

![AI 网页化 Hero](assets/screenshots/webified-hero.jpg)

### 图片按上下文出现在对应内容附近

![上下文媒体与分点布局](assets/screenshots/webified-sections.jpg)

## 功能特点

- 一键从当前 Markdown 生成 HTML 预览。
- 在 Obsidian 内部以自定义视图打开，无需生成永久 HTML 文件。
- 支持导出 HTML 到 vault 内指定目录。
- 支持 Obsidian 内链、Markdown 链接、图片、视频、音频、表格、代码块、callout。
- AI 预览支持内存缓存，重复打开同一篇内容时可复用结果，减少 token 消耗。
- 关闭预览页会清理 iframe 与 DOM，但当前运行期间的 AI 预览缓存会保留。
- 支持 DeepSeek 与火山引擎等 OpenAI 兼容接口。
- AI 提示词可在插件设置中自定义。

## 安装方式

### 手动安装

1. 下载本仓库。
2. 把整个文件夹放到你的 Obsidian vault：

   ```text
   .obsidian/plugins/beautiful-html-preview/
   ```

3. 确保目录中至少包含：

   ```text
   main.js
   manifest.json
   styles.css
   ```

4. 重启 Obsidian，或在设置里刷新第三方插件。
5. 在 `设置 -> 第三方插件` 中启用 `Beautiful HTML Preview`。

## 使用方式

打开任意 Markdown 笔记后，可以：

- 点击左侧 ribbon 的闪光按钮。
- 或在命令面板中运行 `将当前文档转换为美观 HTML`。

预览页顶部提供：

- `刷新`
- `AI 润色预览`
- `AI 网页化预览`
- `导出 HTML`

## AI 设置

普通快速预览不需要 API Key。

如果要使用 `AI 润色预览` 或 `AI 网页化预览`，请在插件设置中填写：

- 服务商：DeepSeek / 火山引擎
- API Key
- Base URL
- 模型名
- 最大输出 tokens
- 润色提示词 / 网页化提示词

### 安全说明

真实 API Key 只会保存在你本地 Obsidian 插件数据文件里：

```text
.obsidian/plugins/beautiful-html-preview/data.json
```

本仓库刻意不包含 `data.json`。请不要把自己的 `data.json` 提交到 GitHub。

仓库中提供的 `data.example.json` 只用于说明字段结构，不包含任何真实密钥。

## 示例配置

```json
{
  "provider": "deepseek",
  "temperature": 0.3,
  "maxTokens": 8192,
  "aiPreviewCacheSize": 5,
  "deepseek": {
    "apiKey": "",
    "baseUrl": "https://api.deepseek.com/chat/completions",
    "model": "deepseek-chat"
  },
  "volcengine": {
    "apiKey": "",
    "baseUrl": "https://ark.cn-beijing.volces.com/api/v3/chat/completions",
    "model": ""
  }
}
```

## 开发说明

这是一个轻量级 Obsidian 插件，当前没有构建步骤，核心文件是：

- `main.js`
- `manifest.json`
- `styles.css`

修改后可以直接复制到 vault 的插件目录中测试。

## 许可证

MIT
