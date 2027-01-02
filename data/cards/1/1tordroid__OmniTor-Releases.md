# 1tordroid/OmniTor-Releases

⭐ 5 · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/1tordroid/OmniTor-Releases) · [官网](https://omnitor.tordroid.com/) · 个人维护

**安卓上的 AI 网关应用：聚合 390+ AI 并带执行助理**

面向 Android 用户的 AI 聚合客户端：内置 OmniRoute 网关，在手机本机提供 OpenAI 兼容地址（127.0.0.1:20128/v1）供任意 OpenAI API 应用调用；支持以网站账号（免 API key）接入 ChatGPT、Gemini、Claude、Grok 等服务，通过 Merge all 将多模型多账号合并为单一模型名，99% 配额时自动切换。附带可执行操作的 Assistant（打开应用、读屏、MCP 连接器）、语音通话、文件读写与修复、图片视频编辑和手机端编程工具链。以 APK 发布。离线本地模型功能已在 1.16.0 版撤下，标记为稍后回归。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 手机本地 OmniRoute 网关，提供 OpenAI 兼容 API 地址
- Merge all：多模型多账号合并为单一模型名，99% 配额自动接力
- 网站账号登录接入，无需 API key，支持同一 AI 多账号
- Assistant 支持手机操作、MCP 连接器与语音通话

## 适用场景

- 在手机上用已有账号统一调用多家 AI 服务
- 为手机上其他 OpenAI 兼容应用提供本地网关地址
- 通过助理完成下载、读仓库、编码等多步骤任务
- 对话式编辑照片和视频并保存到相册

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L9: Official OmniTor, an OmniRoute client fork for Android: one OpenAI-compatible address for every app.
> L52: - **One AI gateway on your phone.** A full OmniRoute server runs on the phone at `http://127.0.0.1:20128/v1`. Any a
> L55: - **Merge all AIs and accounts.** One model name, `omnitor`, for all of them. Several accounts of the same AI work 

## 星数曲线

```mermaid
xychart-beta
    title "1tordroid/OmniTor-Releases 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-17 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3c87c5b583c4` · [字段定义](../../DATASET.md)*
