# StaysUp/agentbus-cockpit

⭐ 45 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/StaysUp/agentbus-cockpit) · [官网](https://agentbus.art) · 组织维护

**AgentBus 的自托管浏览器控制台：查看会话、模型调用与成本**

基于 React/TypeScript 的 Web 控制台，随 AgentBus 主项目一同分发（agentbus up -open），也可在本仓库用 Vite 开发服务器单独开发；通过公开 AgentBus API 用 token 连接，展示 agent 会话、每轮结果、每次模型调用及其成本、上下文与工具事件。支持管理 agent 配置、Packages/Library、定时 Automations、多机器接入（agentbus join）与 API key 策略。构建产物为静态 dist/，可由 agentbus 打包或任意静态主机托管。许可证为限制性条款加两年后转 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 展示每个会话、每轮结果与每次模型调用的成本
- 只使用公开 AgentBus API，第三方代码可读取同样的数据
- 管理 agent 配置、自动化任务与多机器接入
- ?recorded 参数可用录制样本离线查看

## 适用场景

- 查看 agent 在我文件夹里做了哪些修改、调了哪些模型
- 按 key 检查各 agent 的权限策略与登录设备
- 配置定时或回合结束后触发的自动化步骤

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: It shows your agents' sessions, every turn, every model call and its cost. It uses only the public
> L76: - **Click a turn** to see its result, its changes, the prompt, the events, every model call with its

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus-cockpit 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 47
    line [20, 21, 22, 25, 26, 27, 28, 29, 30, 33, 38, 39, 40, 42, 44, 45, 45]
```

2026-12-04 20 → 2027-01-02 45（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `210e70dedd21` · [字段定义](../../DATASET.md)*
