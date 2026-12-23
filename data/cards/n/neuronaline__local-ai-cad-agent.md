# neuronaline/local-ai-cad-agent

⭐ 23 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/neuronaline/local-ai-cad-agent) · 个人维护

**通过对话本地生成可 3D 打印参数化 CAD 模型的 Web 应用**

本地优先的 Web 应用：从自然语言提示与参考图生成并迭代编辑参数化 OpenSCAD 模型，agent 通过 7 个结构化工具（读写文件、沙箱内编译校验、加载渲染视图、运行受限 Python、向用户提问）自主迭代。每次构建在 Bubblewrap 隔离容器中执行并验证流形拓扑、体积与边界，渲染 8 视角图供模型自查几何。支持导出 3MF/STL/.scad，含切片器内嵌配置。运行依赖 Linux 或 WSL2，UI 无内置鉴权，仅绑定本机地址。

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

- 对话式生成与编辑参数化 OpenSCAD 模型，内置 BOSL2（螺纹/齿轮/紧固件）
- Bubblewrap 沙箱隔离执行，断网 + 只读挂载 + libseccomp 过滤
- 每次构建确定性校验流形/体积/边界，8 视角图供 agent 视觉自查
- 3MF 导出内嵌 Bambu Studio/OrcaSlicer/PrusaSlicer 切片设置

## 适用场景

- 用自然语言设计可 3D 打印的参数化零件
- 离线环境下通过本地 LLM 生成 CAD 模型
- 导出带切片配置的 3MF 直接送打印机打印
- 审计模型是否存在几何、流形或制造缺陷

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: A local-first web application for **creating and refining parametric 3D CAD models through natural language**. Built
> L17: - **Deterministic Verification & Visual Review:** Validates manifold topology, volume, and bounds on every build, a

## 星数曲线

```mermaid
xychart-beta
    title "neuronaline/local-ai-cad-agent 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-23"]
    y-axis "stars" 15 --> 24
    line [16, 17, 18, 19, 18, 19, 20, 21, 22, 23, 23]
```

2026-11-24 16 → 2026-12-23 23（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `fd30e51584c8` · [字段定义](../../DATASET.md)*
