# ibrahimify/MyHR

⭐ 17 · Python · 推送 2026-12-26 · [GitHub](https://github.com/ibrahimify/MyHR) · [官网](https://ibrahimify.github.io/MyHR) · 个人维护

**面向 HR 人员的本地桌面员工档案与晋升薪酬管理平台**

基于 PySide6 与 SQLite 的 Windows 桌面 HR 管理应用，覆盖员工档案、组织层级、晋升资格计算、年度调薪审批、嘉奖/处分管理、CSV/XLSX 导入导出、数据库备份与审计日志；提供英文/匈牙利文/阿拉伯文界面（阿拉伯文支持 RTL 布局）。仓库按分支划分：master 为 Project Lab 检查点，thesis 为 v1.0.2 发布源码，web 分支为 Next.js/FastAPI 浏览器版，research 分支为策略感知异常检测研究扩展。数据存储于未加密本地 SQLite 文件，需使用合成数据。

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

- 晋升资格按规则实时计算：嘉奖缩短 1-6 个月、处分延迟 1-12 个月
- 审计日志记录操作者快照，账户改名后仍可读
- 三语界面（英/匈/阿）且阿拉伯文切换 RTL 布局
- CSV/XLSX 导入带校验预览，管理员可导出与备份 SQLite 数据库

## 适用场景

- 本地离线管理员工档案、组织架构与晋升审批流程
- 按公司规则配置薪酬增量与晋升时长并跟踪到期名单
- 对员工数据做 CSV/XLSX 批量导入与审计留痕

## 场景标签

 · 领域:企业应用/人力资源管理

## 证据(README 行号)

> L3: MyHR is a Windows desktop application for employee records, organizational hierarchy, promotions, salary increments,
> L35: |`research`|Policy-aware anomaly detection research|

## 星数曲线

```mermaid
xychart-beta
    title "ibrahimify/MyHR 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2027-01-01"]
    y-axis "stars" 9 --> 18
    line [10, 14, 16, 17, 17]
```

2026-12-21 10 → 2027-01-01 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `602a7cbd487c` · [字段定义](../../DATASET.md)*
