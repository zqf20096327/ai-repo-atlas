# limkim0530/limid

⭐ 5 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/limkim0530/limid) · [官网](https://chromewebstore.google.com/detail/cfjamomfbjcjaajibieibjllpaifkmoj) · 个人维护

**划词翻译/查词/改写的 BYOK 浏览器扩展，可接本地模型**

Limid 是开源 Chrome/Edge 扩展，在阅读页面上对选中文本直接执行翻译、查词与改写。用户自带 API key（BYOK），请求从浏览器直达 AI 服务商或本地模型，无账号、无代理服务器。设置、历史与生词本保存在浏览器本地，支持 WebDAV 加密同步。功能包括划词卡片与侧栏工作台、结构化词典条目、设备端 OCR（Tesseract）或视觉模型识图、生词高亮与 Anki/CSV 导出，并按站点配置默认动作与模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种 API 协议接入：OpenAI Chat Completions/Responses、Anthropic Messages、Google Gemini
- 设备端 OCR（Tesseract LSTM，支持英文与简体中文）不发送数据
- 生词本支持网页高亮、复习与 CSV/Anki 导出
- BYOK 直连 + WebDAV 加密同步，无自有服务器

## 适用场景

- 阅读外文网页时划词即译、即查词典
- 识别海报/幻灯片/PDF 中的文字并翻译
- 阅读中收集生词并导出到 Anki 复习
- 配置本地模型实现数据不出本机的翻译

## 场景标签

`OCR` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L23: Limid is an open-source browser extension for translating, looking up, and rewriting selected text directly on the 
> L25: - **Bring Your Own Key (BYOK).** No accounts, no subscriptions, and no developer proxy server. Requests go straight
> L88: |**OpenAI Chat Completions**|OpenAI, Azure OpenAI, DeepSeek, Grok, OpenRouter, Alibaba Cloud Model Studio, GLM, Kim

## 星数曲线

```mermaid
xychart-beta
    title "limkim0530/limid 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2027-01-01 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ad682ce48241` · [字段定义](../../DATASET.md)*
