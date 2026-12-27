# atj393/promt-save-reuse-chatgpt-and-gemini

⭐ 10 · JavaScript · NOASSERTION · 推送 2026-09-05 · [GitHub](https://github.com/atj393/promt-save-reuse-chatgpt-and-gemini) · [官网](https://chromewebstore.google.com/detail/prompt-save-reuse-chatgpt/fldaklkfolpnnlgoejcgcgjmklmheaim) · 个人维护

**浏览器扩展：在 ChatGPT/Gemini 等 7 个聊天界面保存并一键回贴提示词**

Manifest V3 浏览器扩展，把用户在 AI 聊天输入框中键入的文本按会话 URL 存入 chrome.storage.sync，通过单击恢复、双击追加、快捷键保存。支持 ChatGPT、Gemini、Claude、Perplexity、Grok、Mistral、DeepSeek 七个站点，用统一的选择器级联与三种插入路径适配不同编辑器实现，MutationObserver 处理 SPA 重挂载。无弹窗、无账号、无自身网络请求。限制包括平台改版会使选择器失效、单条提示超出 sync 配额不保存、每 URL 仅一条记录、无自动化测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话 URL 保存/恢复/追加提示词，单击、双击与 Ctrl+Shift+1/2 快捷键操作
- 适配 7 个聊天平台的多种编辑器（ProseMirror、Lexical、Quill、textarea）
- chrome.storage.sync 跨设备跟随浏览器配置文件
- 纯 JavaScript、无构建步骤、无依赖

## 适用场景

- 在 ChatGPT 里反复调试提示词，误刷新后一键找回已输入内容
- 把保存的提示词追加到 Gemini 或 Claude 的新对话中复用
- 多台设备间同步常用提示文本

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Save a prompt in the chat box you are already typing in, and paste it back with one click.**
> L15: Prompt Save Reuse stores the text you have typed into an AI chat composer, keyed by the
> L19: It runs on **seven** chat platforms: ChatGPT, Gemini, Claude, Perplexity, Grok, Mistral, and

## 星数曲线

```mermaid
xychart-beta
    title "atj393/promt-save-reuse-chatgpt-and-gemini 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-27 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `66bc4e038838` · [字段定义](../../DATASET.md)*
