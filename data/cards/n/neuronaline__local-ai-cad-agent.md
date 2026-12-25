# neuronaline/local-ai-cad-agent

⭐ 23 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/neuronaline/local-ai-cad-agent) · 个人维护 · 中文 README

**通过对话生成可 3D 打印参数化 CAD 模型的本地 AI 应用**

本地优先的 Web 应用：用户以自然语言和参考图像驱动 agent 编写与修改参数化 OpenSCAD 模型，每次构建进行流形拓扑、体积与边界校验，并渲染 8 视角图供 agent 自检几何。OpenSCAD 与数学脚本在 Bubblewrap 沙箱内隔离运行（断网、只读挂载、seccomp 过滤）。可完全离线经 Ollama 运行，也可接入多家云端 LLM。支持 Three.js 实时预览、版本回滚、3MF/STL 导出及针对打印机配置的切片参数建议。需 Linux 或 WSL2，无内置鉴权。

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

- 文本提示与参考图像生成/编辑参数化 OpenSCAD 模型，内置 BOSL2 支持螺纹、齿轮、紧固件
- 每次构建做流形、体积、边界校验并渲染 8 视角图供 agent 视觉自检
- Bubblewrap 沙箱隔离执行（断网、只读系统挂载、libseccomp 过滤）
- 导出 3MF（嵌入 Bambu Studio/OrcaSlicer/PrusaSlicer 切片设置）、STL 与 .scad

## 适用场景

- 为 3D 打印生成参数化零件模型并直接导出打印文件
- 离线环境下通过本地 LLM 设计 CAD 模型
- 对模型进行几何缺陷与制造可行性的审计

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: A local-first web application for **creating and refining parametric 3D CAD models through natural language**. Built
> L16: - **Chat-Driven Parametric CAD:** Authors and edits clean, parametric OpenSCAD (`model.scad`) from text prompts and

## 星数曲线

```mermaid
xychart-beta
    title "neuronaline/local-ai-cad-agent 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-25"]
    y-axis "stars" 15 --> 24
    line [16, 17, 18, 19, 18, 19, 20, 21, 22, 23, 23]
```

2026-11-26 16 → 2026-12-25 23（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1c625d8d503d` · [字段定义](../../DATASET.md)*
