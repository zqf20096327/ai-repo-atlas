# cyanheads/repo-map

⭐ 66 · Python · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/cyanheads/repo-map) · [官网](https://pypi.org/project/repo-map/) · 个人维护

**用 LLM 为仓库每个文件生成注释并输出 Markdown 树的 CLI**

Python 命令行工具：遍历仓库，将符合条件的文件发送到 OpenRouter 模型，为每个文件生成描述、易错点提示、维护标记、架构角色、关键依赖与重构/安全建议，并以树形结构写入 Markdown 报告。分析结果缓存于 SQLite，按文件 SHA-256、模型与分析契约判断缓存有效性，变更文件才重发。默认跳过凭据类路径并遵循目标仓库 gitignore 规则，发送前确认文件数量与体积，支持 --dry-run 预览。需 Python 3.12+ 与 OpenRouter API key。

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

- 逐文件 LLM 分析并生成树形 Markdown 报告
- SQLite 缓存增量分析，仅重发变更文件
- gitignore 规则与默认排除清单过滤发送内容
- --dry-run 无 key 预览将发送的文件清单

## 适用场景

- 为新接手的开源仓库生成逐文件导读文档
- 代码评审前了解各文件的架构角色与易错点
- 排查仓库中的重构机会与安全隐患

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: repo-map walks a repository, sends each eligible file to an OpenRouter model, and writes the results as a tree to `<
> L19: Set an OpenRouter API key, then run repo-map with uv, no install step needed:

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/repo-map 星数(近 7 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-02", "2026-12-03"]
    y-axis "stars" 63 --> 68
    line [64, 65, 66, 64, 67, 66, 66]
```

2026-10-31 64 → 2026-12-03 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8db6e3f999c8` · [字段定义](../../DATASET.md)*
