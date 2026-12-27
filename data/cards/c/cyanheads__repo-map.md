# cyanheads/repo-map

⭐ 66 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/cyanheads/repo-map) · [官网](https://pypi.org/project/repo-map/) · 个人维护

**开发者 CLI：用 LLM 为仓库每个文件生成 Markdown 树状注释**

repo-map 遍历目标仓库，将符合条件的文件全文发送给 OpenRouter 模型，为每个文件生成描述、贡献者易错点、维护标志、架构角色、关键依赖及重构/安全建议，并以树形结构写入 Markdown 报告。分析结果缓存在 SQLite 中，按文件 SHA-256、模型与分析契约版本判断缓存有效性，重跑时只发送有变化的文件。发送前有确认提示与 --dry-run 列表；默认跳过凭据类配置、私钥文件并应用 Git ignore 规则。需要 Python 3.12+ 与 OpenRouter API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个文件生成描述、易错点、维护标志、架构角色、关键依赖等字段
- SQLite 缓存按 SHA-256/模型/契约版本判定，增量重分析
- --dry-run 无需 API key 即可列出将发送的文件
- 默认跳过私钥与凭据文件，遵循多级 .gitignore 规则

## 适用场景

- 为接手或审计的陌生仓库生成文件级导览报告
- 代码变更后只重分析改动文件以维护仓库地图
- 发送前用 --dry-run 核查将上传的源码范围

## 场景标签

 · 领域:开发者工具/代码文档

## 证据(README 行号)

> L2:  Map a repository as a Markdown tree with LLM-written notes on each file.
> L6: repo-map walks a repository, sends each eligible file to an OpenRouter model, and writes the results as a tree to `<
> L42: |`OPENROUTER_MODEL_NAME`|No|`anthropic/claude-sonnet-5.6`|Any OpenRouter model ID|

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/repo-map 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-27"]
    y-axis "stars" 65 --> 68
    line [67, 66, 66]
```

2026-11-28 67 → 2026-12-27 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ebd21ac0caf5` · [字段定义](../../DATASET.md)*
