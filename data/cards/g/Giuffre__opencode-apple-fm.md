# Giuffre/opencode-apple-fm

⭐ 28 · Shell · MIT · 推送 2026-11-18 · [GitHub](https://github.com/Giuffre/opencode-apple-fm) · 个人维护

**让 OpenCode 使用 macOS 内置 AFM 本地模型的适配插件**

一个安装脚本加 OpenCode 插件的组合，把 macOS 27 内置的 Foundation Model（fm serve）以 OpenAI 兼容 provider 形式接入 OpenCode，并支持工具调用。插件 applefm-compat 重写出站请求：移除 AFM 不支持的 JSON Schema 关键字 pattern、缩短工具描述以适配 8192 token 上限。安装脚本自动检查环境、备份并更新 OpenCode 配置、安装 LaunchAgent 并跑冒烟测试。限制包括 8192 token 上下文、需 macOS 27+ 与 Apple Silicon、服务无认证须仅限 localhost。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 fm serve 直接提供本地模型，无 API key、无账户、初始下载后可离线使用
- applefm-compat 插件重写工具 schema 以兼容 AFM（移除 pattern、截断描述）
- install.sh 幂等安装：环境检查、配置备份、LaunchAgent、端到端冒烟测试

## 适用场景

- 在 OpenCode 中接入 macOS 内置 AFM 作为免费本地编码模型
- 在无法联网或不愿使用云 API 的环境运行 AI 编码助手
- 为 OpenCode 配置带工具调用的本地模型 provider

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A distributable setup for using the **Foundation Model built into macOS 27** inside OpenCode as an OpenAI-compatible
> L36: The tool schemas sent by OpenCode are not compatible with AFM: they contain the JSON Schema keyword `pattern` (in t

## 星数曲线

```mermaid
xychart-beta
    title "Giuffre/opencode-apple-fm 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 13 --> 29
    line [14, 23, 25, 27, 28, 28]
```

2026-12-06 14 → 2026-12-19 28（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5da0f5683d50` · [字段定义](../../DATASET.md)*
