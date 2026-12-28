# Wolfe-Jam/faf

⭐ 19 · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Wolfe-Jam/faf) · [官网](https://faf.one) · 个人维护

**为 AI 编程工具提供项目上下文的 YAML 文件格式规范**

该仓库收录 .faf 项目事实格式及其兄弟格式 .fafm（记忆）与 .fafa（agent 卡片）的规范文档，含 JSON Schema、一致性测试文件与示例，本身不含可执行代码。三种格式均为 UTF-8 编码的 YAML 1.2，已向 IANA 注册媒体类型。附 33 槽位确定性评分机制（按活跃槽位计算填充率，划分 Bronze 至 Trophy 等级），配套 faf-cli 工具可生成并评分文件。有效文件仅要求可解析且含 faf_version 与 project.name，其余字段均可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 YAML 格式均经 IANA 注册媒体类型（application/vnd.faf+yaml 等）
- 33 槽位确定性评分：同一文件在任何符合规范的打分器下得分一致
- 通过各工具读取的文件（project.faf、AGENTS.md、CLAUDE.md）或 MCP 服务器接入
- 附 JSON Schema、一致性测试文件与有效/无效示例

## 适用场景

- 为参与多个 AI 编程工具的项目维护统一的项目上下文文件
- 按规范文档与 Schema 校验 .faf/.fafm/.fafa 文件
- 用 faf-cli 生成并评分项目的 project.faf

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: This repository holds the specifications for `.faf` and its two sibling formats, with their JSON Schemas, conformanc
> L75: FAF works with Claude, Cursor, Codex, Goose, OpenCode, Warp, Grok and Gemini, through the files each tool reads (`p

## 星数曲线

```mermaid
xychart-beta
    title "Wolfe-Jam/faf 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-24", "2026-12-28"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-29 18 → 2026-12-28 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ff1dc96e4e36` · [字段定义](../../DATASET.md)*
