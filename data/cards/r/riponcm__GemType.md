# riponcm/GemType

⭐ 170 · JavaScript · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/riponcm/GemType) · [官网](https://gemtype.matily.org) · 个人维护

**用自有 Gemini key 的开源语法检查与文本改写助手**

GemType 是开源的浏览器扩展、桌面应用与手机键盘，在任意网站的文本框、Microsoft Word、桌面应用及移动端做语法/拼写/标点检查与文本改写（Fix/Improve/Shorten/Formal/Casual/My/English 七种），并将多语言翻译为英文。运行机制为自带密钥：用户在 Google AI Studio 获取免费 Gemini API key，文本直接从设备发送至 Google，无 GemType 服务器、无账户、无追踪；默认 On demand 模式仅在触发时发送文本。安装途径覆盖 Chrome/Edge/Firefox 商店、Google Play、App Store、桌面安装包（.dmg/.exe/.AppImage）及 Word 加载项。Google Docs 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器扩展、桌面应用、Android/iPhone 键盘、Word 加载项多形态分发
- 自带 Gemini API key，文本直接从设备发送至 Google，无中间服务器
- 七种改写按钮含自定义风格（My）与多语言译英（English），改写前有预览
- On demand 默认模式仅发送变更段落以节省免费配额

## 适用场景

- 在 Gmail、LinkedIn、X、Reddit 等网站输入时检查并修正语法
- 把 Banglish/Hinglish 等罗马化文本改写为地道英文
- 在桌面任意应用中选中文字一键修复或改写后回贴
- 无需订阅费用地获得逐条修改理由的语法建议

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L28: **GemType is a free, open-source AI writing assistant and Grammarly alternative.** It checks grammar, spelling and 
> L50: 2. **Get a free Gemini API key** at aistudio.google.com/apikey: sign in with Google, click **Create API key** — no 
> L123: - The text you ask GemType to check is sent **only** to Google's Gemini API (`generativelanguage.googleapis.com`),

## 星数曲线

```mermaid
xychart-beta
    title "riponcm/GemType 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 154 --> 171
    line [155, 159, 160, 161, 163, 164, 165, 166, 167, 165, 166, 167, 168, 169, 170]
```

2026-11-07 155 → 2026-12-07 170（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `39e6a7bfc830` · [字段定义](../../DATASET.md)*
