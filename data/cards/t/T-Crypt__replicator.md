# T-Crypt/replicator

⭐ 28 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/T-Crypt/replicator) · [官网](https://t-crypt.github.io/replicator/) · 个人维护

**工程师用一句话生成可验证实体模型并导出 CAD/3D 打印**

Replicator 是面向工程师的 3D 建模工作台：用户选定的语言模型生成 JSON 格式的 BuildProgram（有序实体建模操作列表），由 manifold3d 内核逐步构建，14 项测量检查验证结果，每个零件含尺寸、材料与质量。支持 27 种操作（Rao 喷管、渐开线齿轮、NACA 翼型、ISO 273 螺孔），提供 Dissect 爆炸视图、剖面、逆向拆解、Blender Cycles 渲染，导出 STEP/DXF/STL/URDF 等格式。多数功能无需模型即可使用；几何计算与切片均在本地 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语言模型生成 BuildProgram，manifold3d 内核逐步构建并经 14 项测量检查
- 27 种建模操作，含按公式与 ISO 标准表计算的参数化零件
- MCP 服务器形式供 agent 驱动，每次写入先验证再构建
- 支持 24 种格式导入与 STEP/DXF/STL/3MF/GLB/URDF/MJCF 导出

## 适用场景

- 用自然语言设计机器零件并导出 STEP 供 CAD 使用
- 生成可打印模型并经印刷床适配检查后送 3D 打印
- 通过 MCP 让 agent 程序化地构建与验证几何模型
- 导入现有 STEP/STL 模型做逆向拆解分析

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L22: Replicator is a 3D workshop for engineers. A language model you choose plans the object and writes a
> L23: **BuildProgram**: an ordered list of solid-modelling operations in JSON. The manifold3d kernel builds it step
> L38: objects, point Replicator at any OpenAI-compatible endpoint (llama.cpp, Ollama, vLLM or a hosted API); see

## 星数曲线

```mermaid
xychart-beta
    title "T-Crypt/replicator 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-21"]
    y-axis "stars" 20 --> 29
    line [21, 23, 24, 25, 26, 27, 28, 28]
```

2026-11-22 21 → 2026-12-21 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `48ffe42c6410` · [字段定义](../../DATASET.md)*
