# azaleakita/Baitizhan

⭐ 3 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/azaleakita/Baitizhan) · 个人维护 · 中文 README

**面向高校备考的纯原生跨端 AI 刷题与错题诊断套件**

覆盖 macOS/iPadOS（SwiftUI）与 Windows（WinUI 3）的零 WebView 刷题应用：导入 PDF/图片/DOCX 等资料后由 AI 提取结构化题库并生成学科 Skill 模板变量，刷题中提供即时点拨、多轮流式追问与 LaTeX 公式渲染；答错后按 SSE 5 标签协议渲染 Bento 错题诊断仪表盘。内置 Apple Vision 离线 OCR，本地监听 127.0.0.1:17322 提供 REST 接口与 CLI 供外部 AI Agent 读写题库，并可与配套 TaskSlip 任务条联动同步复习计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Apple Vision 离线 OCR 与混合文本层提取，导入 PDF/图片/DOCX 等 10 余种格式
- 纯 SwiftUI 递归 LaTeX 解析与 2D 排版引擎，零网络依赖
- OpenAI 格式接口兼容，内置 DeepSeek/通义千问/Kimi/硅基流动/OpenAI 预设
- 本地 LocalControlServer 提供 REST 与 baitizhan CLI，支持外部 Agent 推题与热刷新

## 适用场景

- 导入试卷或复习笔记生成全科题库并离线刷题
- 刷错题时向 AI 多轮追问薄弱知识点
- 考前查看错因分布与章节风险冲刺清单
- 用外部 AI Agent 通过本地接口读写题库与推题

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: **百题斩（Baitizhan）** 是一款专为高校复习与全科备考打造的**零 WebView、纯原生**智能刷题应用，现已原生覆盖 **macOS（SwiftUI + Apple HIG）**、**iPadOS 17+（Swif
> L15: 你只需导入任意学科的试卷、PDF、Word、图片截图或复习笔记，内置 AI 即可自动提取结构化题库、生成该学科专属的系统提示词变量，并在刷题过程中提供**实时错题点拨、多轮追问、原生 LaTeX 公式渲染**以及**流式可视化 B
> L52: - **答错即时点拨 + 多轮流式追问**：兼容所有 OpenAI 格式接口（支持直接填 Base URL 自动补全 `/chat/completions`，内置 DeepSeek / 通义千问 / Kimi / 硅基流动 / O

## 星数曲线

```mermaid
xychart-beta
    title "azaleakita/Baitizhan 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `48106680afb8` · [字段定义](../../DATASET.md)*
