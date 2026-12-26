# RomainTheLowCodeBeardedBear/sharepoint-spfx-copilot-studio-3d-agent

⭐ 4 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/RomainTheLowCodeBeardedBear/sharepoint-spfx-copilot-studio-3d-agent) · 个人维护

**SharePoint 内嵌 3D 入职游戏，可接入 Copilot Studio 问答**

以 SPFx Web Part 形式部署在 SharePoint 内部网的 3D 冒险游戏：新员工扮演小熊，通过探索营地、温泉等地点完成 HR 相关任务，进度保存在 SharePoint 列表。关键机制：19 个熊 NPC 均可通过游戏内界面（无 iframe）与 Copilot Studio agent 对话，问题携带玩家位置与任务进度上下文，回答提到地点时可触发角色带路；无中间服务器，浏览器以玩家账号直连 agent。Copilot Studio 为可选，缺省时使用脚本对话。当前定位为 demo，仅完成首个任务线，支持法/英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 游戏内直接调用 Copilot Studio agent，无需 iframe 与中间服务器
- 每个问题携带角色、地点、任务进度上下文
- 回答命名地点时可触发游戏内带路导航
- 全部 3D 模型以代码构建，无外部素材

## 适用场景

- 企业内部网中以游戏化方式完成新员工入职
- 在 SharePoint 页面内嵌与 HR 知识对话的 agent
- 作为 SPFx + Copilot Studio 集成的技术参考实现

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Low Code Bearded Bear Park is a 3D adventure game for new employees that runs inside a SharePoint intranet. You are 
> L64: - **Copilot Studio** gives the bears their answers, through an agent on the Microsoft Copilot harness. It is option

## 星数曲线

```mermaid
xychart-beta
    title "RomainTheLowCodeBeardedBear/sharepoint-spfx-copilot-studio-3d-agent 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-24 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7ffc342d020e` · [字段定义](../../DATASET.md)*
