# bendanxiaogou520/dsh-workspace-kit

⭐ 3 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bendanxiaogou520/dsh-workspace-kit) · 个人维护 · 中文 README

**AI 编程助手工作空间的运维脚本：记忆体检、页面速览、备份推送**

从作者真实使用 40 多天的 AI 工作空间中提炼出的三个脚本，分别处理 AI 助手长期工作空间的三个问题：check_memory.py 对 MEMORY.md 索引做体积、重复、漏更新、日志超期等检查；check_pages.py 为项目页自动生成带真实行号的速览块与章节导航；sync-to-github.ps1 做 commit+推送并校验远端确认。Python 与 PowerShell 编写，拷贝进工作空间即可运行；技能部分已移至独立的 dsh-skills 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- check_memory.py 六项记忆索引体检，--fix 归档超期日志
- check_pages.py 自动生成含真实行号章节导航的项目页速览块
- sync-to-github.ps1 带代理探测、15 秒超时与推后远端确认
- 检查阈值以常量形式暴露，可按需调整

## 适用场景

- 防止 AI 助手换会话后丢失工作空间的规则与进度
- 接手旧项目时快速定位项目页关键信息
- 确保本地文档备份真的推送到远端

## 场景标签

 · 领域:开发者工具/AI 工作空间运维

## 证据(README 行号)

> L12: 一套跑在 AI 编程助手工作空间里的运维脚本 + 技能。
> L14: AI 助手最大的毛病是**会忘**：上下文一压缩、会话一换，昨天定下的规则、上周踩过的坑全没了。这套东西处理"记忆"这件事的三个具体故障：
> L104: Ops scripts and skills for an AI assistant's long-term workspace.

## 星数曲线

```mermaid
xychart-beta
    title "bendanxiaogou520/dsh-workspace-kit 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `0aeacd2ce69b` · [字段定义](../../DATASET.md)*
