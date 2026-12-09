# drankush/VoxRad

⭐ 36 · Python · GPL-3.0 · 推送 2026-11-13 · [GitHub](https://github.com/drankush/VoxRad) · [官网](https://voxrad.gitbook.io/voxrad) · 个人维护

**面向放射科医生的本地语音转写与报告格式化桌面应用**

VOXRAD 是一款面向放射科医生及住院医师的语音转写应用，将口述音频转为结构化报告。提供两条工作流：先用转写模型生成文本、再按预定义指令模板由 LLM 重构格式化；或用多模态模型直接输入音频与模板（实验性）。支持自定义模板与指南文件（如 BIRADS.md），API 密钥可加密存储，兼容任意 OpenAI 格式端点与本地部署模型。提供 macOS .app 与 Windows .exe 安装包；仓库已归档，开发转向 VOXRAD2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双工作流：转写模型+模板重构，或多模态模型直接输入音频
- 兼容任意 OpenAI 格式 Base URL，支持本地部署模型端点
- API 密钥可密码加密并可运行时锁定/解锁
- 可自定义模板与指南文件（HRCT_Thorax.txt、BIRADS.md 等）

## 适用场景

- 放射科医生口述检查并生成结构化报告
- 按科室模板（如 BIRADS/TIRADS）规范报告格式
- 通过本地部署模型处理敏感音频数据

## 场景标签

`语音识别` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L21: VOXRAD is a voice transcription application for radiologists leveraging voice transcription and large language mode
> L25: This application leverages the power of generative AI to efficiently transcribe and format radiology reports from a

## 星数曲线

```mermaid
xychart-beta
    title "drankush/VoxRad 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-12-09"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-10 35 → 2026-12-09 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fae87f2e8d4d` · [字段定义](../../DATASET.md)*
