# loophalt/hukix

⭐ 26 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/loophalt/hukix) · [官网](https://hukix.dev) · 组织维护

**终端编码 agent：一条提示生成完整网站/应用并内置安全扫描**

以 Python 3.10+ 标准库实现的终端编码 agent（Claude Code 风格），流程为：规划→选脚手架→写文件→运行构建→自我修复→用内置的 Loophalt 安全扫描器扫描。支持读取任意 URL 做站点画像（技术栈、SEO 信号、sitemap、联系人）。零第三方依赖，自带 Flask/FastAPI/Express/Next.js 脚手架；通过环境变量接入各家模型，支持四种本地运行时预设与 --offline 模式阻止任何提示外发。安装方式为 git clone 后 pip install；REPL 提供 /doctor、/plan、/scan、/undo、/model、技能包与子 agent 定义等命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单提示全流程：规划→脚手架→构建→自修复→Loophalt 安全扫描
- 内置 14+ 模型提供方与四种本地运行时预设，--offline 模式仅允许 loopback
- 支持从 Claude Code、Codex、Cursor、Copilot 等迁移既有配置
- 技能/命令/子 agent/插件包均可打包为可安装的 bundle

## 适用场景

- 一条命令生成 SEO 就绪的落地页或 Web 应用
- 离线环境下用本地模型做不出网的编码任务
- 把其他编码 agent 的配置一键迁移到 Hukix

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Hukix is a terminal coding agent (Claude Code-style) built around one
> L21: > Hukix is the agent shell of a bigger programme: every tool in the
> L104: are in docs/providers.md. Inside a session,

## 星数曲线

```mermaid
xychart-beta
    title "loophalt/hukix 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 28
    line [4, 8, 18, 19, 21, 26, 25, 26, 26]
```

2026-12-06 4 → 2026-12-24 26（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b79154e95b68` · [字段定义](../../DATASET.md)*
