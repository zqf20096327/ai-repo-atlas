# oll4com/spaceapp

⭐ 27 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/oll4com/spaceapp) · [官网](https://spaceapp.dev) · 组织维护

**自托管工作区：多个 AI 编码 CLI 在持久房间并排运行**

以 Docker Compose 栈部署的 Web 应用，将终端窗口替换为房间（rooms）与面板（panes），每个面板承载一个 AI 编码 CLI、copilot、浏览器或工具；面板共享记忆、Vault 凭据、网关、技能与 MCP 服务器。内置 Nous 代理读取各面板进度、按目标（/goal）分轮推进并在发布、删除等操作前征询用户。安装器自动装 Docker、校验镜像 SBOM 与来源证明；self-hosted 安装存在 Known Limitations，容器非针对恶意工作负载的沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每房间可运行最多 16 个 AI 编码助手/终端/工具，房间保活使会话持续运行
- Nous 代理读取面板进度并按 /goal 分轮工作，敏感操作前征询用户
- Vault 填充登录凭据而不向代理展示；网关优先使用订阅而非 API key
- 提供 backup/restore、doctor --fix、owner 密码重置等运维命令

## 适用场景

- 在自己服务器上并排运行多个 AI 编码 CLI 处理同一仓库
- 给 Nous 设定隔夜目标让其自主推进测试修复并在 push 前询问
- 统一管理多个编码助手的登录凭据与订阅/API key 调用顺序

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: SpaceApp is a web app you run on your own machine with Docker. It replaces a wall of terminal windows with **rooms*
> L31:  🤖 15 AI coding CLIs Run up to 16 AI coding assistants, terminals and tools per room. Rooms stay warm, so their ses

## 星数曲线

```mermaid
xychart-beta
    title "oll4com/spaceapp 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 19 --> 32
    line [20, 30, 31, 27, 27]
```

2026-11-20 20 → 2026-12-19 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cab5e44ad9b6` · [字段定义](../../DATASET.md)*
