# iamahsanmehmood/saie

⭐ 19 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/iamahsanmehmood/saie) · 个人维护

**MCP 服务器：AI agent 读取图纸并构建、校验 SketchUp 模型**

SAIE（SketchUp Automation & Intelligence Engine）是一个 MIT 许可的开源 MCP 服务器（Beta），注册 97 个工具、27 条命令，让 Claude、Cursor 等 AI 程序读取 PDF、DXF 与扫描图纸，按真实尺寸构建 .skp 模型，对自身产物截图检查并修正碰撞、悬空构件等问题，并与图纸叠加比对贴合度。可在 SketchUp 2025 内实时操作打开的模型（70 工具），也可离线无需 SketchUp 直接生成 .skp（27 工具），并导出 GLB、OBJ、IFC 等 9 种格式。需 Python 3.10+ 与 Git，目前从 GitHub 安装、尚未上 PyPI。53 条建筑规范检查不进行构件设计，仍需工程师决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册 97 个 MCP 工具，支持在线 SketchUp 2025（70）与离线 .skp 文件模式（27）
- 读取 PDF、DXF 与扫描图纸的文本、尺寸与比例，并与模型叠加比对
- 52 条碰撞、悬空、楼梯通行等检查与 53 条轻钢/木/混凝土/砌体规范规则
- 导出 GLB、OBJ、STL、PLY、IFC、DAE、KMZ、DXF、JSON 九种格式

## 适用场景

- 给 AI agent 一套建筑图纸，让它生成并自检 .skp 模型
- 在已打开的 SketchUp 2025 窗口中让 agent 建墙、开洞、查碰撞
- 不装 SketchUp 时从命令行检查、统计和转换 .skp 文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L17: SAIE (SketchUp Automation & Intelligence Engine) is a free, open-source MCP server. It lets Claude, Cursor and othe
> L85: It registers **97** MCP tools and **27** commands. Every one is described in What SAIE can do, in detail. File read

## 星数曲线

```mermaid
xychart-beta
    title "iamahsanmehmood/saie 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-12-04 15 → 2027-01-02 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6166708ffd74` · [字段定义](../../DATASET.md)*
