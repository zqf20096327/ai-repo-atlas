# regularentropy/hakata

⭐ 3 · C# · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/regularentropy/hakata) · 个人维护

**BYOK 桌面翻译器：用你自己的 OpenAI 兼容 API 翻译文本**

基于 .NET 10 / Avalonia 的跨平台桌面文本翻译应用，用户自带 OpenAI 兼容端点的 API key 使用（BYOK），无订阅与按词计费。支持每个槽位独立选择 provider 与模型、分层模型路由、385 种语言与自动检测语言路由、回译与 diff 高亮、术语表、长文分块、转写、语音输入/朗读、可搜索历史、token 与费用追踪、多配置档及 7 种界面语言。Windows/Linux/macOS 提供自包含安装包，历史与 key 本地加密存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个 provider 槽位，每个槽位独立 provider·model 与 HTTP 代理/自定义 header 配置
- 385 种语言选择器与自动检测语言的目标语言路由规则
- 回译与版本 diff 高亮、Alternatives & Word Insights、术语表一致性规则
- 本地存储与加密：DPAPI/Keychain/AES-256-GCM，token 与费用追踪

## 适用场景

- 用自己已有的 OpenAI 兼容 API 在桌面端翻译文本
- 全局热键或双击复制的快速翻译悬浮窗
- 按场景为不同翻译层级分配不同成本的模型
- 需要术语表保持领域术语一致的翻译工作

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8:  A desktop text translator that runs on your own provider: any OpenAI-compatible API, your key, your bill.
> L44: - **An OpenAI-compatible endpoint** - Opper or OpenRouter, the two this build is tested against, or any other `/cha
> L90: 3. Type, paste or drop a text and press **Translate**.

## 星数曲线

```mermaid
xychart-beta
    title "regularentropy/hakata 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9ff33e8a64c2` · [字段定义](../../DATASET.md)*
