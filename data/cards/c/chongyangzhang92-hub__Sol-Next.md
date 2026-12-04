# chongyangzhang92-hub/Sol-Next

⭐ 127 · Kotlin · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/chongyangzhang92-hub/Sol-Next) · [官网](https://chongyangzhang92-hub.github.io/Sol-Next/) · 个人维护 · 中文 README

**Android 手机 AI 智能体：后台虚拟屏自动操作真实 App**

面向 Android 10–16 的移动端 AI 智能体应用，通过后台独立虚拟屏自动执行跨应用任务（如搜索、沟通、消息、表格处理），支持多任务并发与长期后台任务。采用 Rust 2024 + Kotlin 构建，内置 54 项本地离线工具（语音、地图、二维码、办公、音频等），高危操作（支付、发消息）默认暂停交由人工确认。公开版零内置 API 密钥（BYOK），支持 DeepSeek、OpenAI 等云端及本地 Ollama 接入。以 ARM64/universal APK 分发，源码在 Source-Available 许可下公开，二次开发与商用须获作者书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台独立虚拟屏执行真实 App 操作，不占用前台主屏
- 54 项本地离线核心工具零 Token 完成，高危动作人工确认
- BYOK 接入 DeepSeek/OpenAI/Anthropic/Gemini/本地 Ollama
- 提供 APK 下载与 SHA-256 签名校验

## 适用场景

- 让智能体在后台代为操作手机 App 完成搜索与沟通流程
- 在主力机上运行不干扰日常使用的自动化任务
- 断网环境下使用离线语音、地图、二维码等本地工具

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **手机智能体 · 智能 App · 面向 Android 10–16 的原生 Rust 2024 + Kotlin 移动 AI 智能体与自研端侧套件（`v0.2.0` 正式版）**
> L20: **Sol Next 是一款能真正放进 Android 主力机日用的手机 AI 智能体与原生自研端侧套件。**
> L56: > **最佳性能与性价比体验建议**：推荐使用 **DeepSeek 官方直连 API**（`https://api.deepseek.com/v1`）——输入完 API Key 后点击**「拉取模型」**，优先选择 **Flas

## 星数曲线

```mermaid
xychart-beta
    title "chongyangzhang92-hub/Sol-Next 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3 --> 138
    line [14, 20, 33, 43, 53, 64, 86, 102, 115, 127]
```

2026-11-23 14 → 2026-12-04 127（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `59047cf0033f` · [字段定义](../../DATASET.md)*
