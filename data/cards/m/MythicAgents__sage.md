# MythicAgents/sage

⭐ 70 · Python · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/MythicAgents/sage) · 组织维护

**Mythic C2 内的 AI 操作员代理：读写操作数据并按批准执行任务**

Sage 以 Mythic 容器形式安装到 Mythic 服务器，通过 Mythic API 驱动回调、载荷、任务、凭据等操作面，并结合 BloodHound 图谱进行推理。提供 conversation（只读）、supervised（逐动作审批）与实验性 auto（仅经 GOAD 实验室验证）三种权限模式，运行 observe/model/select/execute/verify 循环。状态记忆保存在模型外的 Engagement State Ledger 数据库中，写入需证据封套与校验哈希。README 声明其处于活跃开发阶段，仅限授权使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Supervisor 加最多七个专家代理的 LangGraph 代理图，提示词以 markdown 文件外置可编辑
- supervised 模式逐动作审批卡，auto 模式由确定性控制器拥有执行机制
- Engagement State Ledger：模型外持久化状态，写入需 proof envelope 与 sha256 校验
- MCP_Manager 桥接第三方 MCP 服务器，Ghostwriter 代理只读查询报告数据

## 适用场景

- 在授权红队行动中以对话方式查询 Mythic 操作状态
- 由代理提出具体 Mythic 任务并经人工批准执行
- 基于 BloodHound 图谱分析攻击路径
- 多天评估中跨会话保存并校正已验证的行动成果

## 场景标签

`聊天机器人` `网络安全` · 领域:对话与助手

## 证据(README 行号)

> L5: **Sage is an AI operator that lives inside your C2 and works under your direction.** It reads your live Mythic
> L14: function outside one. It gives operators an AI/LangGraph interface to Mythic through its API: it can drive the
> L19: Sage is built for supervised, operator-approved work in Mythic. **Conversation** mode reads and answers;

## 星数曲线

```mermaid
xychart-beta
    title "MythicAgents/sage 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 51 --> 71
    line [52, 53, 54, 55, 56, 57, 58, 59, 62, 68, 70, 70]
```

2026-11-25 52 → 2026-12-24 70（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `24ad4963db83` · [字段定义](../../DATASET.md)*
