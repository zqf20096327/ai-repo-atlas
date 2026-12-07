# kirill-markin/repo-to-text

⭐ 209 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kirill-markin/repo-to-text) · [官网](https://pypi.org/project/repo-to-text/) · 个人维护

**把代码仓库结构转成单个文本文件，便于与 LLM 讨论**

repo-to-text 是一个 Python 命令行工具，将目录结构与文件内容转换为带 XML 标签的单个文本文件，输出包含目录树与 markdown 代码块形式的文件内容，结果自动复制到剪贴板。支持通过 .repo-to-text-settings.yaml 以 gitignore 规则配置忽略项、通配符包含、按词数拆分输出，支持 --stdout 管道用法。README 开头警告不建议将整仓扁平化后粘贴给 AI，建议让 coding agent 自行访问仓库。提供 PyPI 安装与 Docker 运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将目录树与文件内容生成单个 XML 标签结构的文本文件
- gitignore 规则驱动的忽略配置与通配符包含
- 输出自动复制到剪贴板，支持 --stdout 管道
- 按最大词数拆分输出文件

## 适用场景

- 把项目代码转成文本发给 LLM 讨论开发与调试问题
- 按 ignore 规则裁剪仓库快照后分享
- 用管道将仓库文本接入其他命令行流程

## 场景标签

 · 领域:开发者工具/LLM 辅助编码

## 证据(README 行号)

> L10: `repo-to-text` converts a directory's structure and contents into a single text file. Run it from the terminal to g
> L4: > **Please don’t use `repo-to-text` to flatten your entire repo and paste it into an AI chat or coding agent as one 

## 星数曲线

```mermaid
xychart-beta
    title "kirill-markin/repo-to-text 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-20", "2026-12-07"]
    y-axis "stars" 208 --> 213
    line [211, 212, 210, 209, 209]
```

2026-11-07 211 → 2026-12-07 209（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9551b8861922` · [字段定义](../../DATASET.md)*
