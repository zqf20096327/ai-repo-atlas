# cyanheads/repo-map

⭐ 66 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/cyanheads/repo-map) · [官网](https://pypi.org/project/repo-map/) · 个人维护

**CLI 工具：为仓库生成带 LLM 文件注释的 Markdown 树**

以 Python CLI 形式发布的开发者工具：遍历仓库，将符合条件的文件文本发送至 OpenRouter 模型，为每个文件生成描述、易错点、维护标记、架构角色、关键依赖与重构/安全建议，并输出为 Markdown 树报告。分析结果缓存于 SQLite，按 SHA-256、模型与分析契约版本判定复用，增量运行仅重发变更文件。运行前需确认上传范围，默认跳过私钥、二进制与凭证类配置文件。需要 Python 3.12+ 与 OpenRouter API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个文件生成六类 LLM 注释（描述/易错点/维护标记/架构角色/依赖/重构建议）
- SQLite 缓存按文件哈希与模型复用分析，增量只重发变更文件
- 发送前确认与 --dry-run 列表，默认排除私钥与凭证文件
- uvx 免安装运行，尊重 Gitignore 规则链

## 适用场景

- 接手陌生开源仓库时快速生成带注释的代码结构图
- 重构前为每个文件标注维护风险与依赖关系
- 代码评审前排查贡献者易踩坑的文件

## 场景标签

 · 领域:开发者工具/代码文档生成

## 证据(README 行号)

> L6: repo-map walks a repository, sends each eligible file to an OpenRouter model, and writes the results as a tree to `<
> L96: |`src/repo_map/`|The package: CLI, scanner, parsers, OpenRouter client, cache, and report writer|

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/repo-map 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-23"]
    y-axis "stars" 65 --> 68
    line [67, 66, 66]
```

2026-11-24 67 → 2026-12-23 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e1a2e1bf0211` · [字段定义](../../DATASET.md)*
