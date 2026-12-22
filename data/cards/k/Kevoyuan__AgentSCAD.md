# Kevoyuan/AgentSCAD

⭐ 49 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Kevoyuan/AgentSCAD) · [官网](https://agentscad.vercel.app) · 个人维护

**面向设计者的自然语言生成并校验 OpenSCAD 模型的 CAD agent**

开源 CAD agent，将自然语言描述或本地导入的尺寸图纸转换为可编辑的 OpenSCAD 源码、STL 网格与 PNG 预览，并支持对现有 STEP 实体的英文编辑。每次变更后本地重建几何体并执行检查，自动修复默认一次尝试。提供浏览器工作区（Bun/SQLite）、CLI（含 doctor/render/validate/verify 等子命令）、MCP stdio 服务器与 TypeScript SDK 四种接入方式；几何验证无需模型 key，模型请求发往用户在 Settings 中配置的 provider。README 附自建装配基准与外部 CADGenBench 提交结果及局限说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言/图纸生成 OpenSCAD，本地执行、测量并比对投影
- STEP 实体英文编辑默认离线执行，带读回校验与 reviewRequired 标记
- 几何验证器按规格报告 PASS/FAIL/SKIP/ERROR/NOT_RUN，可无模型 key 运行
- 提供 CLI、MCP 服务器（modeling/verification/agent/core/cad-import 等配置档）与 TypeScript SDK

## 适用场景

- 输入文字或尺寸图纸生成可编辑的 3D 打印用模型
- 用英文指令修改已有 STEP 实体并核验受保护特征未变
- 让编码 agent 或 MCP 客户端调用本地 CAD 工具链
- 对 STL 网格按规格做尺寸与装配检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  An open-source CAD agent that designs, verifies, and iterates.
> L14: Describe a part or import a dimensioned drawing locally to generate editable OpenSCAD, an STL mesh and a PNG previe
> L121: |Let an MCP client call CAD tools|Configure a local stdio server and choose a profile below.|

## 星数曲线

```mermaid
xychart-beta
    title "Kevoyuan/AgentSCAD 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22"]
    y-axis "stars" 24 --> 51
    line [26, 27, 28, 29, 30, 41, 49, 49]
```

2026-11-23 26 → 2026-12-22 49（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `143845567ef7` · [字段定义](../../DATASET.md)*
