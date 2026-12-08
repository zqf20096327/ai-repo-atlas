# EL4CTEO/rust-blender-mcp

⭐ 168 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/EL4CTEO/rust-blender-mcp) · 个人维护

**给 LLM 客户端接入 Blender 的 Rust MCP 服务器**

以 Rust 实现的 Blender MCP 服务器，提供 26 个类型化工具覆盖建模、材质、UV、烘焙、动画、渲染与导出，减少模型直接写 Python 的需要；每次修改以事务执行，附带场景 diff、单步撤销与失败回滚；支持带标注的截图视觉反馈，Python 执行可在 guarded 策略或 --exec off 下运行。通过 npm/cargo 安装，一条命令注册到 Blender 扩展，README 附带与 mcp-for-blender 的性能基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个类型化工具覆盖建模/材质/UV/烘焙/动画/渲染/导出
- 事务式修改：单步撤销、场景 diff、失败回滚
- guarded Python 执行策略与 --read-only 模式
- 附带可复现的基准测试脚本 docs/bench.mjs

## 适用场景

- 让 Claude 等 MCP 客户端通过自然语言操作 Blender 场景
- 为游戏资产生成管线接入 Blender 自动化
- 需要只读或受限执行环境的 LLM-Blender 集成

## 场景标签

 · 领域:3D/LLM工具集成

## 证据(README 行号)

> L11: - **26 typed tools** for modelling, materials, UVs, baking, animation, rendering and export, so the model rarely ha
> L30: claude mcp add --scope user blender -- rust-blender-mcp

## 星数曲线

```mermaid
xychart-beta
    title "EL4CTEO/rust-blender-mcp 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 76 --> 176
    line [84, 112, 168, 168]
```

2026-12-05 84 → 2026-12-08 168（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `29518529a25b` · [字段定义](../../DATASET.md)*
