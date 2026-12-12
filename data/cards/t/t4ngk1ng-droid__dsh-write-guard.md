# t4ngk1ng-droid/dsh-write-guard

⭐ 3 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/t4ngk1ng-droid/dsh-write-guard) · 个人维护 · 中文 README

**给 DSH Agent 加文件写入防护：写前查内容、写后校验、留审计链**

面向 DeepSeek Harness（DSH）的文件写入防护插件。写前在 pre-execute 检查 write/edit 及可识别的 Shell 写入目标与内容（27 条内置规则、可执行扩展名、PE/ELF 等文件头、编码折叠、熵线索）；写后读回文件做哈希核对与全文重扫，并以哈希链记录审计日志。支持 dry-run→enforce 分阶段启用、项目级自定义规则、对话内改配置与插件自校验。Node.js 实现，零运行时依赖，要求 Node.js >= 20。README 明确它是启发式检测，不替代杀毒软件，写后阻断不自动回滚。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写前内容扫描（27 条规则）+ 写后读回哈希校验与全文重扫
- 哈希链审计日志（audit.jsonl）与断链校验工具
- 项目级 write-guard.rules.json 自定义规则
- dry-run 模式与插件自身文件指纹自校验

## 适用场景

- 防止 Agent 把带下载执行行为的脚本写进工作区
- 试用新 Agent 时先 dry-run 观察误报再启用拦截
- 保留每次写入决策的可校验审计记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: **dsh-write-guard**（别名 **dsh防护**）是面向 DeepSeek Harness 的 DSH 文件写入防护插件：在 Agent 写入前检查拟写入内容与可识别的 Shell 写入目标，写入后读回校验并记录审
> L55: tools/pre-execute

## 星数曲线

```mermaid
xychart-beta
    title "t4ngk1ng-droid/dsh-write-guard 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a0335f7b0ca5` · [字段定义](../../DATASET.md)*
