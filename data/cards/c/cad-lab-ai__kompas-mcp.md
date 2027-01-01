# cad-lab-ai/kompas-mcp

⭐ 13 · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/cad-lab-ai/kompas-mcp) · [官网](https://cad-lab.xyz/app/?utm_source=github&utm_medium=referral&utm_campaign=desktop_download&utm_content=kompas-mcp-about#download) · 组织维护

**让 Claude 等 MCP 代理在 КОМПАС-3D 中直接建模出图的连接器**

КОМПАС-3D 的 MCP 服务器（KompasAgent），把 Claude、Codex、Cursor 等支持 MCP 的代理接入用户已打开的 КОМПАС 会话：代理按阶段建造和修改零件与装配、读取图纸与明细表、检查间隙、做剖切与视图截图并以数字汇报。关键机制是按阶段编辑——每阶段对应一条撤销记录，Ctrl+Z 一次回退；阶段结束前做重建错误、干涉与自定义条件校验。不支持从零生成文件，模型保持可编辑。要求 Windows x64、КОМПАС v19+、.NET Framework 4.8，无需管理员权限和系统 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按阶段编辑：单次 Ctrl+Z 回退整个阶段，支持中止与撤销
- 阶段结束校验：重建错误、体干涉、间隙/质量等数值条件
- 导出 STEP/IGES/STL 与 PDF/DXF/PNG，可读取图纸
- 安装器自动配置 Claude Code/Desktop、Cursor、Codex、VS Code、Gemini CLI 等 8 类代理

## 适用场景

- 让代理在 KOМПАС 中按自然语言建造法兰、减速器等零件与装配
- 检查图纸空栏目和缺公差的尺寸
- 修改中心距等参数后验证哪些配合失效
- 将装配导出为 STEP 交付下游

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: MCP-сервер для КОМПАС-3D. Подключает Claude, Codex, Cursor и любого другого агента с поддержкой MCP к
> L54: - **Правит только этапами.** Этап — одна запись в отмене КОМПАС: всё, что агент сделал за шаг, снимается одним
> L69: - Агент с поддержкой MCP: Claude Code, Claude Desktop, Codex, Cursor, VS Code (Copilot), Gemini CLI, Windsurf,

## 星数曲线

```mermaid
xychart-beta
    title "cad-lab-ai/kompas-mcp 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-16", "2026-12-22", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-02 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f92095e9e45e` · [字段定义](../../DATASET.md)*
