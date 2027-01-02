# ashlrai/phantom

⭐ 12 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ashlrai/phantom) · [官网](https://phm.dev) · 个人维护

**给开发者的编码 agent 舰队协调工作台**

一个开源工作台，用于运行编码 agent、协调多机舰队并审查其产出。将已登录的编码 CLI、云端/API 资源与本地模型统一接入，通过持久 agent bus 共享任务，按能力、容量与配额路由任务；提供 Fleet 总览、任务控制、资源池、工具清单、Owner 收件箱与发布流水线等界面。Agent 自动选任务、开 PR、合并并发版，人作为 Owner 仅处理密码、2FA、设备审批与付款。常驻自治默认休眠，需注册 per-user 守护进程激活。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多机舰队协调：持久 agent bus、任务路由与 per-machine provider 登录
- 按 capability/capacity/quota 路由任务而非单一 provider 排队
- CLI + 浏览器控制台 + macOS 桌面应用三形态（三平台可用）
- 自治产出证据链：完成运行、合并 PR、发布版本分开呈现，未知值保持可见

## 适用场景

- 用多个编码 agent（Claude Code、Codex 等）并行处理开发任务
- 跨多台电脑统一查看与调度 agent 工作
- 让 agent 舰队自主开 PR、合并并发版，人只做方向把控

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Phantom is an open-source workbench for running coding agents, coordinating a fleet, and reviewing their work.**
> L5: Bring signed-in coding CLIs, supported cloud and API resources, and tool-capable local models into one workbench. Co
> L25: Agents run the factory; the human owner acts as a passive board member. Agents pick work, open pull requests, merge

## 星数曲线

```mermaid
xychart-beta
    title "ashlrai/phantom 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `bcc0c418a9a9` · [字段定义](../../DATASET.md)*
