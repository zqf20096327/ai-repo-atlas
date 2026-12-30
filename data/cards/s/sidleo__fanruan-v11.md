# sidleo/fanruan-v11

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sidleo/fanruan-v11) · 个人维护 · 中文 README

**用 CLI 与 AI Agent 操作帆软报表 FineReport V11 的工具集**

提供独立命令行工具 frcli11 与 Agent skill fanruan-v11，面向 FineReport V11（帆软）的报表开发与运维自动化：覆盖服务器多实例配置、报表/数据集查询预览、PDF/Excel/RTF/图片/CSV 导出、CPT/FVS 模板检查与受控编辑、定时任务管理、远程设计 RPC 调用（基线含 44 个服务/208 个方法）。写入操作有授权目录、占锁备份等安全规则；验证基线为 Designer 11.5.18 + 服务端 11.0.28，其他环境需重新核对基线，标准登录不覆盖 SSO/验证码。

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

- report 命令组含 41 个子命令（查询/导出/检查/创作/结构编辑/FVS 只读分析）
- 远程设计 RPC 随包基线：44 个服务、208 个方法
- 导出内置产物魔数与出错页检查，写前授权范围/占锁/备份机制
- 同时以 CLI 与 Agent skill 两种形态提供

## 适用场景

- 命令行批量导出报表为 Excel/PDF/CSV
- 让 AI Agent 代为查询报表数据、巡检模板性能
- 管理定时任务并查看运行记录与日志
- 对 CPT/FVS 模板做结构检查与受控编辑

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **用命令行和 AI Agent 操作 FineReport V11（帆软报表）：查报表、预览数据集、导出 Excel/PDF、编辑 CPT 模板、管理定时任务、调用远程设计 RPC。**
> L10: `fanruan_v11` 提供独立命令行工具 **`frcli11`** 和 Agent skill **`fanruan-v11`**，面向报表开发、运维自动化与 Agent 工作流；使用独立的 `~/.frcli11/` 配
> L48: 已有依赖时也可直接 `PYTHONPATH=src python3 -m frcli11 ...`；内置启动入口是 `references/frcli11` / `references/run.py`。skill 安装入口为 `~

## 星数曲线

```mermaid
xychart-beta
    title "sidleo/fanruan-v11 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `0b33548e200d` · [字段定义](../../DATASET.md)*
