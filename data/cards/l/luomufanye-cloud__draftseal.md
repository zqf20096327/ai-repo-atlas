# luomufanye-cloud/draftseal

⭐ 25 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/luomufanye-cloud/draftseal) · 个人维护 · 中文 README

**给 AI Agent 宿主用的 CAD/DXF 制图与几何质检工具包**

以 Skill 与本地 stdio MCP 工具集形式接入 Claude Code、Codex、OpenCode、Cursor 等 Agent 宿主，提供离线 DXF 出图、PDF 图纸逆向转 DXF、本机 AutoCAD 多窗口读写、三维参数化内核（CadQuery/IfcOpenShell/FreeSewing）入口与几何实测质检。内置 29 个行业图种与 98 条已查证标准题录的选标索引，交付前由独立 reviewer 基于哈希锁定原件取证审查。要求 Python 3.11–3.12，MIT 许可，原名 Luomu CAD，1.0.0 起迁移至本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线 DXF 出图、PDF 转可编辑 DXF、几何质检（零长度/重复线/自交/尺寸覆盖）
- 覆盖 29 个行业图种、98 条已查证国标/行业标准题录的选标索引
- 独立审查门禁：reviewer 基于哈希锁定原件与实测读回取证
- 接入 CadQuery/IfcOpenShell/FreeSewing 原装三维内核

## 适用场景

- 让 Agent 按行业标准绘制室内、机械、景观等图纸并导出 DXF
- 把 PDF 图纸逆向转成可编辑 DXF 并保留字形线宽
- 对生成的图纸做交付前独立审查与几何质检

## 场景标签

 · 领域:工程设计/CAD 工具

## 证据(README 行号)

> L5: **面向 AI Agent 的 CAD 制图工具，支持离线 DXF 出图、几何质检和独立交付审查。**
> L19: 面向 **Claude Code、Codex、OpenCode、Cursor、CodeBuddy、Gemini CLI** 等 Agent 宿主的通用工程制图 Skill 与本地 stdio MCP 工具集：把 **离线 DXF 
> L23: - **独立审查门禁**：每一份图纸交付前都要交由 `luomu-cad-reviewer` 基于哈希锁定原件与实测读回独立取证，**工具调用成功不算数**。

## 星数曲线

```mermaid
xychart-beta
    title "luomufanye-cloud/draftseal 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 26
    line [19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-30 19 → 2026-12-19 25（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `4506f3052930` · [字段定义](../../DATASET.md)*
