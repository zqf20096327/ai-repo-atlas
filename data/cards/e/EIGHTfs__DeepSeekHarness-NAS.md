# EIGHTfs/DeepSeekHarness-NAS

⭐ 38 · Shell · 推送 2026-12-29 · [GitHub](https://github.com/EIGHTfs/DeepSeekHarness-NAS) · [官网](https://deepseek-ai.github.io/deepseek-harness/) · 组织维护 · 中文 README

**DeepSeek Agent 框架的群晖/飞牛 NAS 原生安装包**

将 DeepSeek Harness（dsh）智能体框架打包为群晖 DSM `.spk` 与飞牛 fnOS `.fpk` 套件，在 NAS 原生运行、无需容器。功能覆盖：套件中心安装与自动更新（支持自建套件源）、Web UI 多模型与自定义 OpenAI 兼容端点配置、内置反向代理（dsh 原生端口仅限本机）、门户图标免密登录、公网 IP 一律 403 的局域网限制、命令行 dsh/pnpm 包装器。数据按版本目录隔离，升级自动继承上一版配置与会话；提供迁移、CPU 配额、卸载残留清理等运维脚本，发版由 GitHub Actions 自动对齐官方 tag 构建 x86_64/arm64 双产物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DSM `.spk` / fnOS `.fpk` 原生打包，无需 Docker，套件中心可安装与自动更新
- 内置反向代理与局域网限制：反代端口对外，dsh 原生端口仅本机，公网 IP 返回 403
- 数据按版本目录隔离，升级自动继承上一版 `.dsh`（设置/凭据/插件/会话）
- GitHub Actions 自动对齐官方更新，同一脚本产出 x86_64 / arm64 双包

## 适用场景

- 在群晖或飞牛 NAS 上本地部署 DeepSeek 智能体框架，不走容器
- 局域网内通过 Web UI 配置多模型与自定义 OpenAI 兼容端点
- 需要多版本共存、升级回退且保留会话数据的长期运行部署

## 场景标签

 · 领域:AI 应用部署/NAS 工具

## 证据(README 行号)

> L3: DeepSeek Harness（dsh）的 NAS 适配包：群晖 DSM `.spk` / 飞牛 fnOS `.fpk`，在 NAS 原生运行，无需容器。
> L14: |Web UI|多模型配置、自定义 OpenAI 兼容端点|`http://<NAS-IP>:30800`（spk）/ `:3080`（fpk）|

## 星数曲线

```mermaid
xychart-beta
    title "EIGHTfs/DeepSeekHarness-NAS 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 25 --> 39
    line [26, 27, 28, 30, 31, 32, 33, 34, 35, 36, 38, 38]
```

2026-12-02 26 → 2026-12-31 38（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `eb569013d33f` · [字段定义](../../DATASET.md)*
