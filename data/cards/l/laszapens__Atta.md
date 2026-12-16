# laszapens/Atta

⭐ 72 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/laszapens/Atta) · 个人维护

**供 LLM agent 驱动的参数化 CAD 内核：先测量验证再交付**

用 JSON spec 描述零件的参数化 CAD 内核，核心几何、测量与校验全部以 numpy 实现：agent 写入 spec 后，Atta 构建几何并返回包围盒、体积、壁厚、拓扑等实测数值，verify 给出 pass/degraded/fail 三态判定与回执，deliver 仅导出通过校验的模型。15 个工具经 MCP 暴露给 Claude Desktop、Cursor、ZCode 等宿主；Blender 仅作为渲染与 GLB/BLEND 导出的可选后端；另支持 DSH 插件与 Antigravity 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- spec 即模型：同一 spec 重建得到相同几何哈希
- 三态校验（pass/degraded/fail）与带修复提示的错误码
- describe 约 0.3 秒返回实测数值与 ASCII 剖面，替代截图判断
- 15 个 atta_ 前缀 MCP 工具，覆盖建模、测量、校验、装配与雕刻

## 适用场景

- 让 LLM agent 生成可校验闭合实体的参数化零件
- 3D 打印前做壁厚、可打印性等设计规则检查
- 通过 spec 参数空间采样求解目标尺寸的零件变体
- 导出 GLB/OBJ/STL/STEP/DXF 交付文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Atta is a parametric CAD kernel meant to be driven by an LLM agent. You write a
> L177: ## Connecting an agent
> L181: The server speaks stdio JSON-RPC. Print the config for your host and paste it in:

## 星数曲线

```mermaid
xychart-beta
    title "laszapens/Atta 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 34 --> 75
    line [37, 38, 41, 42, 43, 46, 49, 52, 53, 55, 56, 58, 60, 67, 69, 71, 72, 72]
```

2026-11-17 37 → 2026-12-16 72（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `244638b87289` · [字段定义](../../DATASET.md)*
