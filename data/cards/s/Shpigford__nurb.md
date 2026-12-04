# Shpigford/nurb

⭐ 671 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**让 AI 把自然语言描述变成可 3D 打印零件的桌面 CAD 应用**

桌面应用（先发 Apple silicon，Windows/Linux 后续），用户用自然语言描述零件，接入的 AI agent（Claude Code、Codex、Gemini、Cursor、Grok，用用户自己的订阅）生成 Python 参数化模型，实时 3D 查看器展示每次改动。内置 15 条可打印性检查规则、27 个打印机配置、参数滑块、多点标注、多色与文字刻印、装配体与版本历史；建模与导出本地运行，AI 调用需联网。1.0 起移除 0.x 的命令行与 PyPI 包，改为本地数据库存储项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入用户已有的 AI agent（Claude Code/Codex/Gemini/Cursor/Grok）生成参数化零件
- 15 条可打印性检查规则针对精确 B-rep 实体运行，结论带坐标定位
- 导出 3MF 内嵌打印设置，支持直连 Bambu Studio/OrcaSlicer/PrusaSlicer
- 27 个打印机配置文件与多色、装配体、版本历史支持

## 适用场景

- 用自然语言快速生成适配实物尺寸的打印件
- 长时打印前自动生成小尺寸配合测试件验证公差
- 管理多个相关零件的项目并一键排盘导出多色 3MF
- 通过分享链接让他人浏览并下载零件模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L21: The chat inside the app runs the agent you already have: Claude Code, Codex, Gemini, Cursor or Grok, on your own su
> L90: You never have to read this, but for the curious: a part is a small Python function the AI writes, and its keyword 

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 611 --> 676
    line [622, 624, 616, 631, 633, 634, 635, 636, 637, 639, 645, 647, 650, 651, 654, 656, 657, 659, 665, 671, 671]
```

2026-11-01 622 → 2026-12-04 671（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `ba2ac560aaa4` · [字段定义](../../DATASET.md)*
