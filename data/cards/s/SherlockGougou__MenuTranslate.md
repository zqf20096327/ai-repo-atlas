# SherlockGougou/MenuTranslate

⭐ 5 · Swift · MIT · 推送 2026-11-30 · [GitHub](https://github.com/SherlockGougou/MenuTranslate) · 个人维护 · 中文 README

**常驻 macOS 菜单栏的翻译工具，用 LLM 端点翻译并自动复制**

Swift/SwiftUI 编写的 macOS 菜单栏翻译应用：连接用户自选的翻译端点，支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini generateContent 四种协议，翻译成功后自动写入剪贴板，并在本机保存最近 50 条历史。API Key 存入 Keychain，无遥测、账号或云同步；为每种目标语言保存四种语气预设或自定义要求。无 Dock 图标，从源码构建运行，只用 Apple 系统框架，无第三方运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种文本协议接入：OpenAI Chat/Responses、Anthropic Messages、Gemini generateContent
- API Key 存入 macOS Keychain，不含遥测、账号或远程同步
- 本机保存最近 50 条翻译历史，一键复制
- 仓库内置 OpenAI 兼容本地 mock，无需 API Key 可试跑完整流程

## 适用场景

- 在 macOS 菜单栏随时翻译并自动粘贴到剪贴板
- 接入自建网关或本机服务作为翻译后端
- 按目标语言维护不同的语气/风格翻译偏好

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: MenuTranslate 是一个常驻 macOS 菜单栏的轻量翻译工具。它连接你选择的翻译端点，支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 和 Ge
> L19: - **自带模型**：配置自定义端点和响应类型，支持 OpenAI Chat、OpenAI Responses、Anthropic、Gemini；快速选择按 DeepSeek、GLM、OpenAI、Anthropic、Gemini

## 星数曲线

```mermaid
xychart-beta
    title "SherlockGougou/MenuTranslate 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-11"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-02 4 → 2026-12-11 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f075957a61b0` · [字段定义](../../DATASET.md)*
