# ilkido-dot/proof-of-done

⭐ 3 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ilkido-dot/proof-of-done) · 个人维护 · 中文 README

**为 Claude Code 加验证门：改档须附收验报告才放行**

一套 Claude Code 配置与 Stop hook 脚本：当本轮修改了文件（或消息含 high-risk 关键词）而回复缺少 [Verification]／【收驗】报告时，hook 拦截回复并要求补交。通过 PostToolUse 记录与工作目录比对（git 或全量扫描）两种方式检测文件变更；附带工作规则模板（风险分级、核验清单）与经验教训文件，任务前读入避免重复犯错。连续拦截两次后放行并警告，避免卡死。作者声明非 Anthropic 官方产品，仅检查报告格式、不核实内容真伪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stop hook 拦截缺【收驗】报告的回复，双重检测文件变更（工具记录＋目录比对）
- git 仓库比对 HEAD/git status，非 git 目录扫描路径/大小/修改时间，含扫描上限保护
- 工作规则模板＋lessons.md 经验文件，任务前读入历史教训
- permissions.ask 对 git push、rm 等不可逆命令先询问

## 适用场景

- 让 Claude Code 改完代码必须重开文件、跑测试并报告已验/未验项
- 把任务中踩过的坑沉淀成 lessons.md，下个任务前自动读入
- 对 git push、删除等不可逆命令增加人工确认

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Makes Claude Code check its own work before handing it back, and report in a fixed format what it verified and what 
> L27: |Verification gate|`hooks/verify_gate.py`|Stop hook: if files changed this turn, or your message says "high-risk", 

## 星数曲线

```mermaid
xychart-beta
    title "ilkido-dot/proof-of-done 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `62b768838d62` · [字段定义](../../DATASET.md)*
