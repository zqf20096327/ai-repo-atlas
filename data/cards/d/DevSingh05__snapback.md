# DevSingh05/snapback

⭐ 3 · Python · 推送 2026-11-15 · [GitHub](https://github.com/DevSingh05/snapback) · [官网](https://snapback-navy.vercel.app) · 组织维护

**给租户核验租房广告真伪并推荐合适房源的 agent**

面向租房者的防欺诈 agent：通过 iMessage 或网页输入租房广告（链接、文本、截图），系统将其与房源自身记录核对——CoStar 房产记录、Matterport 3D 扫描、县级业主、德州执照等，输出一条判定与理由，并附真实挂牌链接与租赁办公室联系方式。核心机制为基于 LangChain deepagents 的 Planner 与只读工具子代理团队，判定由代码规则产出。项目源自 HackPrinceton，提供 MCP server 与 FastAPI 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 广告照片与 Matterport 3D 扫描比对定位是否在同一建筑
- 电话哈希比对 CoStar 记录的租赁办公室，不显示号码
- deepagents Planner 后台规划补充检查，下一步需用户 Approve
- MCP server 将核验/推荐功能暴露为 AI 助手工具

## 适用场景

- 收到可疑租房广告，付费前先核验房源与房东身份
- 识别盗用真实房源照片的诈骗广告
- 按预算查找经过核验的真实在租房源

## 场景标签

 · 领域:房产/消费安全

## 证据(README 行号)

> L26: Send SNAPBACK the ad you found, by iMessage or in the one box on the web: a link, its text or
> L101: **5. A Planner works the open gaps, and you approve the next step.** A LangChain deepagents Planner

## 星数曲线

```mermaid
xychart-beta
    title "DevSingh05/snapback 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ffcd6cd4647c` · [字段定义](../../DATASET.md)*
