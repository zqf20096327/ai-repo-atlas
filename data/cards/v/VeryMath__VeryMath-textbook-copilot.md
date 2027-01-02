# VeryMath/VeryMath-textbook-copilot

⭐ 23 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/VeryMath/VeryMath-textbook-copilot) · 组织维护 · 中文 README

**个人部署的教材学习工作台，与 Copilot 对话生成讲解与课件**

本地 HTTP 服务 + 浏览器界面（另有 macOS/Windows 桌面安装包）：左侧用 PDF.js 阅读 PDF 教材，右侧与 Coding Agent 交互，提供教材解析、分层讲解、出题、思维导图、知识图谱、LaTeX Beamer 课件等课程 Skill。模型服务使用用户自己的 API Key（内置多家 Provider 及 OpenAI 兼容接口）。检索、数学核验、公式 LaTeX 生成在本机完成，扫描页 OCR 依赖 Tesseract 与 Poppler。教材与课程记录保存在本机个人目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置课程 Skill：教材解析、讲解、出题、思维导图、知识图谱、LaTeX Beamer 课件
- 内置 Anthropic、OpenAI、Google、DeepSeek 等 Provider，支持自定义 OpenAI 兼容接口
- 桌面版提供 macOS（Apple Silicon）与 Windows 安装包，自带运行环境
- 本机 OCR（Tesseract）、全文检索、数学核验与 HiGHS 求解

## 适用场景

- 导入自己的教材 PDF，按章节提问并获得讲解
- 为课程知识点生成带提示与参考答案的练习卡片
- 从教材章节生成知识图谱和 LaTeX Beamer 课件
- 对扫描版 PDF 教材进行 OCR 后问答

## 场景标签

`知识图谱` `OCR` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: 个人部署的课程学习工作台：左侧阅读教材，右侧与 Copilot 交互。导入自己的教材 PDF，连接一个 LLM API，就能针对任意章节提问、讲解、出题，并生成思维导图、知识图谱和 LaTeX 课件。模型服务使用你自己的 API 账
> L14: - **接入你已有的 LLM**：内置支持 Anthropic、OpenAI、Google、DeepSeek 等常见 Provider，也支持自定义 OpenAI 兼容接口；在「工作区设置」中填入 API Key 即可连接。
> L151: - **教材解析**：把选定页或章节整理为可读的数字教材，提取正文、公式、图片和目录。

## 星数曲线

```mermaid
xychart-beta
    title "VeryMath/VeryMath-textbook-copilot 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-04 21 → 2027-01-02 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a805075d2750` · [字段定义](../../DATASET.md)*
