# mycodespace-ai/devcapsule

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/mycodespace-ai/devcapsule) · [官网](https://devcapsule.mycodespace.ai) · 个人维护

**将编码 agent、IDE 与调试工具置于同一 Docker 容器的开发环境工具**

DevCapsule 用 Docker 容器承载编码 agent 与完整 IDE（PyCharm、IntelliJ IDEA、Rider、Eclipse、VS Code/VSCodium），使 agent 测试的环境与开发者调试的环境一致。通过 `devcapsule project run` 启动项目，默认隔离宿主主目录、SSH key 与桌面会话，宿主访问需逐项审批并可撤销；项目环境以 `.devcapsule/devcapsule.toml` 与平台 lock 文件固定。支持 IDE 设置、插件与 `~/xtras` 工具跨重建持久化，并以仓库内版本化状态文件实现 agent/开发者会话交接。要求 Linux x86-64 或 Windows WSL2，Docker 与 Git；Apple Silicon 仅为实验性源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 与 IDE 共享同一容器内的文件、编译器与测试运行器，可在断点调试 agent 刚构建的代码
- 默认隔离宿主主目录、SSH key 与桌面会话，宿主网络/Docker socket/sudo 等访问需审批
- IDE 设置、插件与 `~/xtras` 工具跨容器重建持久化
- 以 `CURRENT-STATUS.md` 等版本化文件记录工作交接，供下一个 agent 或开发者续接

## 适用场景

- 让编码 agent 在真实项目上无人值守地编辑、构建、测试，同时不交出宿主目录
- 在完整 IDE 调试器中检查 agent 刚写的失败测试
- 为新贡献者一键重建配置化的项目开发环境
- 在 agent 会话间通过仓库状态文件恢复工作现场

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: ## Your coding agent, your IDE and your tools in one container
> L47: - **Let the agent run routine commands.** In a fresh managed setup, Claude Code, Codex and the Antigravity CLI can 
> L81:  uses Docker containers.

## 星数曲线

```mermaid
xychart-beta
    title "mycodespace-ai/devcapsule 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3cdac29bab34` · [字段定义](../../DATASET.md)*
