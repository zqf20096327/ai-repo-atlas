# pennyzhaozhao/AI-interview-Assistant

⭐ 41 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pennyzhaozhao/AI-interview-Assistant) · [官网](https://pennyzhaozhao.github.io/AI-interview-Assistant/) · 个人维护 · 中文 README

**面试准备的本地优先桌面 AI 助手（macOS/Windows）**

InterviewAssistant（应用内名 Jomi）是一款开源桌面应用，覆盖面试前、中、后全流程：整理岗位 JD 与公司资料、构建多个本地知识库、悬浮提示板实时转写语音与截图并生成回答建议、模拟面试逐题评分并导出 PDF、本地历史复盘。macOS 版用 SwiftUI，Windows 版用 WPF/.NET 10，功能保持一致。AI 请求直接发往用户自选服务商，支持 Ollama 本地模型与系统本地语音识别以减少数据离开设备；说话人识别用端侧 CAMPPlus 模型在本机完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 悬浮提示板支持麦克风/系统音频转写、截图问答与流式回答
- 本地知识库支持导入 PDF/DOCX/网页/GitHub 链接
- 端侧 3D-Speaker CAMPPlus 模型区分候选人与面试官，声纹本地加密保存
- 模拟面试生成问题、逐题评分并导出评估 PDF

## 适用场景

- 面试前整理 JD、公司资料并生成调研摘要
- 面试中通过悬浮提示板获取实时回答建议
- 模拟面试练习并获得逐题反馈
- 希望用 Ollama 本地模型减少数据外发的用户

## 场景标签

`语音识别` `文档问答` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  **本地优先、开源的桌面端（macOS / Windows）AI 面试准备与辅助工具**
> L24: - 通过悬浮提示板识别语音、分析截图并生成回答建议；

## 星数曲线

```mermaid
xychart-beta
    title "pennyzhaozhao/AI-interview-Assistant 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 43
    line [15, 18, 19, 21, 23, 24, 27, 30, 32, 33, 34, 35, 37, 39, 41, 41]
```

2026-11-25 15 → 2026-12-24 41（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aeac4aa3e91c` · [字段定义](../../DATASET.md)*
