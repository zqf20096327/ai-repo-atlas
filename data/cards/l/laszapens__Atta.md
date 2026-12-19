# laszapens/Atta

⭐ 72 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/laszapens/Atta) · 个人维护 · 中文 README

**给 LLM 用的参数化 CAD 建模内核：规格驱动+量化验证**

Atta 是面向 LLM 的 3D 建模与 CAD 内核：用户以声明式 JSON Spec v3 描述模型，内核在纯 Python（numpy/scipy/manifold3d/trimesh）中构建几何，按四种 intent 档位测量验证，三态判定 pass/degraded/fail，仅导出通过验证的模型；导出 .glb/.3mf/.stl/.step/.dxf 等格式。核心不依赖 Blender，通过 MCP 服务器接入 agent（4 个核心工具+7 个惰性模块），支持 52 个本地种子。需 Python≥3.10，git clone 源码 pip 安装。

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

- 声明式 JSON Spec v3 驱动，同规格产出确定性几何哈希
- 三态验证（pass/degraded/fail）门控导出，错误带修复提示
- MCP 接入：4 个核心工具约 1,000 schema tokens，7 个按需惰性模块
- 84 种纯几何运算、20 种装配 mate、21 种 2D 草图约束，Blender 可选

## 适用场景

- 让 LLM agent 按规格生成可制造验证的 3D 零件
- 3D 打印前做壁厚、可打印性等 DFM 规则检查
- 脚本化批量构建多零件装配体并导出工程图纸

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: Atta is a zero-Blender, LLM-native 3D modeling & CAD kernel — built as general-purpose **3D modeling hands for LLMs*
> L162: The server speaks stdio JSON-RPC 2.0 with dynamic `notifications/tools/list_changed`:

## 星数曲线

```mermaid
xychart-beta
    title "laszapens/Atta 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19"]
    y-axis "stars" 35 --> 75
    line [38, 41, 42, 43, 46, 49, 52, 53, 55, 56, 58, 60, 67, 69, 71, 72, 72]
```

2026-11-20 38 → 2026-12-19 72（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a4a4a850de11` · [字段定义](../../DATASET.md)*
