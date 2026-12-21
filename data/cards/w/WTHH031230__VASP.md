# WTHH031230/VASP

⭐ 19 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/WTHH031230/VASP) · [官网](https://wthh031230.github.io/VASP/) · 组织维护 · 中文 README

**科研人员：把论文 PDF 自动生成可打印学术海报的 agent 工具**

两阶段流程将科学论文 PDF 转为海报：SemParser 用纯文本 LLM 标注文本行角色、确定性 region growing 计算图表边界，产出标准化资产包；VisComposer 经多轮 Playwright DOM 闭环校验完成版面合成，导出 PNG/打印 PDF/可编辑 PPTX。提供 skills/ 目录下两个自包含 SKILL.md 技能包，可在支持技能的编码 agent 中直接使用；另附论文复现 CLI，支持 5 种执行后端与基准评测。复现批量表格需走 CLI 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SemParser 解析 PDF 并经视觉裁剪校验生成资产包
- VisComposer 基于 Playwright DOM 闭环多轮精修合成海报
- 两个自包含 Agent Skills 技能包（vasp-semparser/vasp-viscomposer）
- CLI 支持 pi-api/pi-chatgpt/codex/claude/agy 等 5 种后端

## 适用场景

- 把自己的论文 PDF 一键生成会议海报（竖版/横版）
- 导出可编辑 PPTX 后续人工调整海报
- 复现论文中的海报生成基准与消融实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L37: - **Drop-In Agent Skills (`PDF → Print PDF + Editable PPTX`):** Both stages are packaged as self-contained `SKILL.m
> L49: |`skills/vasp-semparser/`|Full SemParser PDF geometry &amp; caption-anchored region-growing engine (`caption_cut`, 
> L106: Poster generation (`run_vasp.sh`, SemParser, VisComposer) supports 5 backends (`pi-api`, `pi-chatgpt`, `codex`, `c

## 星数曲线

```mermaid
xychart-beta
    title "WTHH031230/VASP 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 6 --> 20
    line [7, 15, 16, 17, 18, 19, 19]
```

2026-12-02 7 → 2026-12-21 19（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1aa4eddd754a` · [字段定义](../../DATASET.md)*
