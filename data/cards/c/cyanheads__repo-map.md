# cyanheads/repo-map

⭐ 65 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/cyanheads/repo-map) · [官网](https://pypi.org/project/repo-map/) · 个人维护

**开发者仓库文档工具：用 LLM 为每个文件生成注释的 Markdown 树**

repo-map 遍历仓库，将符合条件的文件全文发送给 OpenRouter 模型，生成包含描述、易错点、维护标记、架构角色、关键依赖与重构建议的 Markdown 树形报告。分析结果缓存于 SQLite，按文件 SHA-256 哈希判断复用，仅重发变更文件。默认跳过凭据类文件并遵循 .gitignore 规则，发送前提供确认提示与 --dry-run 预览。以 Python CLI 形式提供，需 Python 3.12+，经 uv 运行或安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个文件生成描述、易错点、维护标记、架构角色与依赖分析
- SQLite 缓存按 SHA-256 哈希复用，仅重发变更文件
- 默认跳过凭据/私钥文件，遵循多级 .gitignore 规则
- --dry-run 无需 API key 即可预览将发送的文件清单

## 适用场景

- 接手陌生开源仓库前生成结构化代码导读
- 为团队仓库维护逐文件架构文档
- 发送代码给 LLM 前用 --dry-run 审查上传范围

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: repo-map walks a repository, sends each eligible file to an OpenRouter model, and writes the results as a tree to `<
> L33: Requires Python 3.12 or newer. repo-map scans the repository first, then asks for confirmation, stating how many fi

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/repo-map 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 64 --> 67
    line [66, 65, 65]
```

2026-12-03 66 → 2027-01-01 65（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9d8fe4508edf` · [字段定义](../../DATASET.md)*
