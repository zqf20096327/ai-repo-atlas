# x5427876/dsh-opencode-free

⭐ 14 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/x5427876/dsh-opencode-free) · [官网](https://www.npmjs.com/package/dsh-opencode-free) · 个人维护 · 中文 README

**在 DeepSeek Harness 中使用 OpenCode Zen 免费模型的插件**

一个 DSH（DeepSeek Harness）插件，注册 OpenCode Zen Free 模型来源：匿名访问为默认路径，插件按免费层的准入检测（工具声明、env 块、TLS 指纹等）调整请求格式；可选配置 Zen API key（仅付费模型）。模型列表按 Zen 官方零价目录懒刷新，支持流式、推理、工具调用与可用性探测。要求精确匹配 DSH 0.3.0-rc.4 与 Node.js 22/24，匿名路径不保证可用，非官方插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 匿名访问 OpenCode Zen 免费模型，无需安装 OpenCode 或单独服务
- 模型列表跟随 Zen 官方零价目录懒刷新，失败时保留缓存
- 详情页提供可用性探测与延迟检查
- 支持流式、推理、工具调用与请求取消

## 适用场景

- 在 DSH 中不装 OpenCode 就接入 Zen 免费模型
- 为 DSH 配置可选的 Zen API key 付费通道
- 查看各模型的可用性与延迟状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Use free OpenCode Zen models in DeepSeek
> L10: Harness (DSH), without installing OpenCode or running a separate server.
> L31: - **Native in DSH.** Models appear under **OpenCode Zen Free** with streaming,

## 星数曲线

```mermaid
xychart-beta
    title "x5427876/dsh-opencode-free 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-29"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 12, 13, 14, 14]
```

2026-11-30 10 → 2026-12-29 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7d74b3524452` · [字段定义](../../DATASET.md)*
