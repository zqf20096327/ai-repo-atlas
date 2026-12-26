# ibrahimify/MyHR

⭐ 17 · Python · 推送 2026-12-24 · [GitHub](https://github.com/ibrahimify/MyHR) · [官网](https://ibrahimify.github.io/MyHR) · 个人维护

**本地运行的人事记录与晋升/薪酬管理桌面应用**

基于 PySide6 与 SQLite 的 Windows 桌面 HR 系统，覆盖员工档案、组织层级、晋升资格计算、年度调薪审批、表彰与处分跟踪、CSV/XLSX 导入、审计日志与数据库备份；支持英语、匈牙利语、阿拉伯语界面（含 RTL）。仓库按分支划分：master 为课程检查点快照，thesis 为 v1.0.2 发布源码与测试，web 为 Next.js/FastAPI 浏览器版，research 为策略感知异常检测研究扩展。数据以未加密本地 SQLite 存储，仅管理员与 HR 专员两类账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 晋升剩余月数按规则实时计算，含表彰减免与处分延迟公式
- CSV/XLSX 导入带校验预览，导出与数据库备份
- 英/匈/阿三语界面，阿拉伯语切换 RTL 布局
- 审计日志快照操作者身份，抗账号改名

## 适用场景

- 离线管理员工档案、组织架构与晋升流程
- 按配置规则处理年度调薪审批清单
- 以匈牙利语或阿拉伯语界面开展日常 HR 操作

## 场景标签

 · 领域:企业信息化/人力资源

## 证据(README 行号)

> L3: MyHR is a Windows desktop application for employee records, organizational hierarchy, promotions, salary increments,
> L24: |`research`|Policy-aware anomaly detection research|

## 星数曲线

```mermaid
xychart-beta
    title "ibrahimify/MyHR 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 18
    line [10, 14, 16, 17, 17]
```

2026-12-21 10 → 2026-12-26 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `67faf224305c` · [字段定义](../../DATASET.md)*
