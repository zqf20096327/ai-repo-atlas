# Joaonino91/plume

⭐ 3 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Joaonino91/plume) · [官网](https://plumetext.com) · 个人维护

**跨应用文本翻译与改写工具，自定义 AI 提供商，Ctrl+C+C 快捷触发**

桌面/移动端工具：在任意应用中选中文字后按 Ctrl+C+C（Mac 为 ⌘+C+C，Android 通过选择菜单或分享），弹出浮窗给出翻译或改写（修正、润色、多风格自定义指令）结果，可一键替换回原文。使用自带 API key 接入 Claude/ChatGPT/Gemini/Mistral/Grok/DeepSeek 六家提供商各三档模型，无自有服务器，文本直接发往所选提供商。提供 Windows 安装包、Mac dmg 与 Android APK；安装包未签名/未公证，需手动放行。支持自定义写作规则、变更逐词高亮、五种界面语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用内 Ctrl+C+C 触发，浮窗展示翻译/改写结果并支持原地替换
- 自带 key 接入 6 家提供商，每家提供 Fast/Balanced/Max 三档模型
- 无自有服务器：文本直接从设备发往所选 AI 提供商，密钥存于系统凭据库
- 跨 Windows/macOS（Apple silicon）/Android 三平台，安装包约 2.5 MB

## 适用场景

- 写邮件或聊天时快速翻译或润色选中的文字
- 用自己的 API key 在任意应用里调用 Claude/DeepSeek 等模型改写文本
- 在 Android 手机上从选择菜单直接翻译或修正文字

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  Translate and fix any text, in any app, with the AI you choose.
> L36: - **Your AI, your key**: Claude, ChatGPT, Gemini, Mistral, Grok or DeepSeek, with three models each (Fast, Balanced
> L152: Plume has no server. Your text goes straight from your computer or phone to the AI you chose, and only when you st

## 星数曲线

```mermaid
xychart-beta
    title "Joaonino91/plume 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `276f4e0fe562` · [字段定义](../../DATASET.md)*
