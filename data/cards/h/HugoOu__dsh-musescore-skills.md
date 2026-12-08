# HugoOu/dsh-musescore-skills

⭐ 3 · Python · MIT · 推送 2026-10-24 · [GitHub](https://github.com/HugoOu/dsh-musescore-skills) · 个人维护 · 中文 README

**让 AI agent 作曲、制谱并数字化扫描乐谱的 MuseScore 技能包**

为 DeepSeek Harness 提供的两个 Agent Skills：musescore-score 让 agent 编写 MusicXML 并经 MuseScore 4 命令行无头制谱，导出 .mscz/PDF/PNG/MIDI/MP3；scan-score-to-musescore 将扫描页或位图 PDF 经谱线拟合、符头检测、音高映射与人工节奏校验转为 MusicXML 再制谱。流水线在判定成功前始终渲染 PNG 自检，因 MuseScore 对非法 MusicXML 静默丢内容。全部本地运行，无 API key 与网络调用。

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

- agent 写 MusicXML + MuseScore 无头 CLI 制谱的确定性流水线
- 扫描乐谱数字化：谱线拟合→符头检测→人工节奏校验→MusicXML
- 导出前渲染 PNG 自检，规避 MuseScore 静默丢内容
- 全本地运行，无 API key、遥测与网络调用

## 适用场景

- 让 agent 按文字描述生成可编辑的 .mscz/PDF 乐谱
- 把扫描页或位图 PDF 乐谱数字化为 MusicXML
- 批量转换/渲染已有 MusicXML 或 .mscz 文件

## 场景标签

`代码生成` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L13: Two Agent Skills for **DeepSeek Harness** that drive MuseScore Studio 4 from the command line. The agent writes **M
> L15: This is not "AI-generated music images". It is a deterministic notation pipeline: the model owns the musical conten


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `4b91a3e6c831` · [字段定义](../../DATASET.md)*
