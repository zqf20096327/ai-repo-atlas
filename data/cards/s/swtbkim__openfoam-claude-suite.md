# swtbkim/openfoam-claude-suite

⭐ 18 · Shell · MIT · 推送 2026-07-09 · [GitHub](https://github.com/swtbkim/openfoam-claude-suite) · 个人维护

**让工程师用自然语言驱动 OpenFOAM CFD 仿真的 Claude Code 技能集**

以 Claude Code 插件形式分发的四个技能：of-sim 完成从自然语言规格到求解器选择、网格生成、算例配置、运行（串行或 MPI 并行）、验证与报告的完整流水线；of-post 提供残差图、力系数、探针、VTK 导出等后处理；of-doctor 按签名分类诊断发散/网格/MPI 失败并给出字典级修复 diff；of-setup 一次性探测机器并生成机器层配置。含分阶段验证门限与失败后有界补救机制，并在 git-clone 安装下可自我改进提交经验。仅支持 Windows+WSL 或 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- of-sim 端到端流水线：spec→求解器/模板选择→网格→配置→运行→验证→报告，每阶段设验证门限
- of-doctor 签名匹配式失败诊断，输出一句话根因与精确 dict diff 修复
- 机器层设计：路径与配置写入 gitignore 的生成文件，插件更新不丢失
- P8 自我改进循环：会话经验回注入 SKILL.md、参考文档与诊断分类并提交

## 适用场景

- 用一句自然语言描述工况直接跑外流场/内流场仿真
- 排查 simpleFoam 等算例发散原因并获取最小修复
- 批量生成残差图、力系数与 ParaView VTK 结果
- 新机器上一条命令完成 OpenFOAM 环境探测与配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Natural-language OpenFOAM v2412 automation as a Claude Code plugin. You say
> L11: - **of-sim** - the pipeline: spec -> solver/template selection -> mesh

## 星数曲线

```mermaid
xychart-beta
    title "swtbkim/openfoam-claude-suite 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-23", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 19
    line [10, 11, 12, 13, 14, 15, 18, 18]
```

2026-12-07 10 → 2027-01-02 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `11ec8c80de0b` · [字段定义](../../DATASET.md)*
