# Shpigford/nurb

⭐ 733 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**与现有 AI 协作的 3D 打印零件对话式 CAD 应用**

免费桌面应用：用户用自然语言描述零件并可选附加照片/PDF/3D 扫描，由用户已订阅的 AI（Claude、Codex、Antigravity、Cursor、Grok）生成 Python 函数形式的零件代码并实时预览 3D 草图。支持点选面/边进行对话或手工修改、版本历史、多床装配、干涉与运动检查、适配 125 种打印机的打印检查与拼板，导出 3MF/STL/STEP/GLB。零件代码在 Mac 沙箱中构建；设计需联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话生成与修改 3D 可打印零件，零件为 Python 函数
- 每次修改自动运行 solids/min_wall 等打印前检查并在问题位置标注
- 适配 125 种打印机尺寸检查，从已装切片器读取打印时间与耗材
- 支持大装配、运动件干涉检测与超床分件打印

## 适用场景

- 为车间设备自制转接件、适配器等打印零件
- 把照片或扫描件转成可打印的实体模型
- 搭建带铰链、抽屉的多件装配项目并逐步组装
- 与 Claude Code/Codex 等终端工具连接共同开发零件

## 场景标签

 · 领域:3D 打印/CAD 工具

## 证据(README 行号)

> L5: nurb is a free app for making 3D-printable parts by talking to the AI you already use. You say what you need in plai
> L16: 2. **Pick your AI.** nurb works with Claude, Codex, Antigravity, Cursor or Grok, on the plan you already pay for. T
> L41: **Print** shows the part on your printer's bed, with how many to make and what else to have ready. Pick another sid

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 647 --> 740
    line [654, 656, 657, 659, 665, 671, 675, 691, 695, 697, 705, 708, 710, 713, 720, 722, 723, 725, 724, 726, 727, 731, 733]
```

2026-11-25 654 → 2026-12-24 733（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e49eb9adad45` · [字段定义](../../DATASET.md)*
