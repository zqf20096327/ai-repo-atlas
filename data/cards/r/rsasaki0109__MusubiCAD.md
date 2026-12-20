# rsasaki0109/MusubiCAD

⭐ 10 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/rsasaki0109/MusubiCAD) · [官网](https://rsasaki0109.github.io/MusubiCAD/) · 个人维护

**面向编码 agent 的参数化 CAD 插件，变更经 dry-run 验证**

以 MCP 服务器与 CLI 形式提供的 Rust 参数化 CAD 工具：agent 通过类型化 DesignPatch 操作编辑带单位的设计参数，工具以 OpenCASCADE 重建几何、比对声明意图、失败则拒绝写入。支持草图/特征/装配/机器人关节建模，导出 STEP、3MF、STL、GLB、SVG 图纸与 URDF；预览在 CPU 上渲染。通过安装脚本获取自包含二进制，以 Claude Code 插件或任意 MCP host 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- patch_dry_run 重建前后模型并输出语义 diff、质量/尺寸变化与干涉检查
- Design Graph 为唯一事实源，参数变更触发完整几何重建
- 导出 URDF 并可在 MuJoCo 中加载验证，关节限位来自设计声明
- reach 查询仅搜索关节限位声明，无需几何内核重建

## 适用场景

- 让编码 agent 设计带参数的机械零件并导出 STEP
- 机器人臂建模、限位检查与 URDF 导出到仿真器
- 参数扫描生成动画并保持模型同步
- 通过 HTML 导出在浏览器查看可交互 3D 模型

## 场景标签

 · 领域:CAD/工程设计

## 证据(README 行号)

> L7:  A parametric CAD plugin for coding agents such as Claude Code. Your agent edits named,
> L95:  Any other MCP host: run the stdio server `musubicad mcp`. Codex, Cursor, and Gemini CLI
> L145: same gate runs on `musubicad patch` for agents that use the CLI instead of MCP. See

## 星数曲线

```mermaid
xychart-beta
    title "rsasaki0109/MusubiCAD 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `ae33ddbf57a8` · [字段定义](../../DATASET.md)*
