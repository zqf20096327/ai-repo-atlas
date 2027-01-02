# DenizOkcu/haze

⭐ 15 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DenizOkcu/haze) · [官网](https://haze.build) · 个人维护

**终端里的开源编码 agent：接本地或托管 LLM 修 bug 写功能**

以 npm 包形式分发的终端编码 agent，可在项目目录内读取/编辑文件、运行命令并检查结果，支持上下文管理、重试与长任务续跑，会话可恢复，常用流程可保存为 Markdown skill，支持 MCP 与 LSP 服务器。通过 /provider 接入任意 OpenAI 兼容端点（Ollama、LM Studio、OpenRouter、OpenAI 等），本地服务器无需 API key。无沙箱与命令审批层，shell 命令以用户权限运行，可越出项目目录。要求 Node.js 22.13+，运行于 macOS/Linux，原生 Windows 尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取/编辑文件、运行命令、后台进程管理（最多 5 个）的终端编码 agent
- OpenAI 兼容端点通用接入，本地 Ollama/LM Studio 无需 API key
- 支持 MCP/LSP 服务器与 Markdown skill 的会话化工作流
- 会话可恢复/fork，含 reasoning effort 分级控制

## 适用场景

- 在终端里让 agent 修复失败测试并验证结果
- 用本地模型对代码库做不受托管的离线编码辅助
- 把团队审查/发布检查流程固化为可复用 skill

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: haze is an open-source coding agent for your terminal. It works with local models and hosted providers.
> L5: Run it in your project and ask it to fix a bug, add a feature, or explain the code. haze can read and edit files, ru

## 星数曲线

```mermaid
xychart-beta
    title "DenizOkcu/haze 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-14", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6cd1a44c6c2d` · [字段定义](../../DATASET.md)*
