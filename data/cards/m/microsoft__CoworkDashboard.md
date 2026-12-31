# microsoft/CoworkDashboard

⭐ 16 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/microsoft/CoworkDashboard) · [官网](https://aka.ms/CoworkDashboard) · 组织维护

**给团队管理者量化 Copilot 使用 ROI 的 Cowork 技能对**

由两个 Microsoft Copilot Cowork 技能组成：成员技能把个人 Copilot 活动转为去标识化摘要（节省小时数、时间价值、工作类型）并邮件发送到共享 Teams 频道；管理技能读取频道，将全员汇总为匿名化的自包含 HTML 仪表盘（Overview、Impact & Value、How Cowork is used 三个页签），发送需确认与批准。配套 Installer Studio 网页在浏览器本地生成预填频道信息的技能 zip。要求 Teams 频道开启邮件功能；发送前成员可删除不想包含的会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 成员/管理两个技能通过共享 Teams 频道协作
- 成员发送前可逐条审查并移除会话，移除内容不参与计算
- 生成自包含 HTML 仪表盘，无需服务器
- Installer Studio 网页在本地构建预配置下载，无外部网络调用

## 适用场景

- 为团队生成 Copilot 采用与工时节省的 ROI 报告
- 管理者本地审阅并分发匿名化的团队生产力仪表盘
- 定制技能以适配团队自有汇报流程

## 场景标签

 · 领域:办公协作/效率分析

## 证据(README 行号)

> L6: **Cowork Team Report** is a two-part Microsoft Copilot **Cowork** solution that shows a team the **ROI**
> L11: - **Cowork Team Report — Team Member skill**. Every teammate runs it on their own work. It turns
> L18: - **Cowork Team Report — Team Dashboard skill** (the manager skill). The manager/lead runs it. It reads the shared

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/CoworkDashboard 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-19", "2026-12-31"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-01 14 → 2026-12-31 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `39164195e53c` · [字段定义](../../DATASET.md)*
