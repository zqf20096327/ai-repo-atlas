# VeryMath/VeryMath-textbook-copilot

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/VeryMath/VeryMath-textbook-copilot) · 个人维护 · 中文 README

**个人自部署的教材学习工作台：读 PDF 教材并生成讲解、习题与课件**

本地 HTTP 服务 + 浏览器界面的课程学习工具：左侧用 PDF.js 阅读教材，右侧与课程 Agent 对话。Agent 读取教材片段后调用内置 Skill，完成教材解析、分层讲解、知识点出题、思维导图、知识图谱和 LaTeX Beamer 课件编译。模型服务使用用户自己的 API 账号，内置 Anthropic、OpenAI、Google、DeepSeek 等服务商并支持 OpenAI 兼容接口。提供 macOS/Windows 桌面安装包与 Node.js 源码部署两种方式；课件编译需本机 XeLaTeX，扫描文字识别需 Tesseract 与 Poppler。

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

- 内置教材解析、讲解、出题、思维导图、知识图谱、LaTeX Beamer 课件等课程 Skill
- 内置多 LLM Provider 接入，支持自定义 OpenAI 兼容接口
- macOS（Apple Silicon）与 Windows 桌面安装包自带运行环境，无需手动装 Node.js
- 教材与课程记录保存在本机个人数据目录，支持目录迁移与备份

## 适用场景

- 导入自己的教材 PDF，对任意章节提问、要讲解、让 AI 出题
- 按章节生成思维导图和知识图谱辅助复习
- 把章节内容编译成 16:9 的 LaTeX Beamer PDF 课件
- 对扫描版教材做 OCR 后结合资料提问

## 场景标签

`文档问答` `知识图谱` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: 个人部署的课程学习工作台：左侧阅读教材，右侧与 Copilot 交互。导入自己的教材 PDF，连接一个 LLM API，就能针对任意章节提问、讲解、出题，并生成思维导图、知识图谱和 LaTeX 课件。模型服务使用你自己的 API 账
> L14: - **接入你已有的 LLM**：内置支持 Anthropic、OpenAI、Google、DeepSeek 等常见 Provider，也支持自定义 OpenAI 兼容接口；在「工作区设置」中填入 API Key 即可连接。
> L23: 课程 Agent：理解要求 → 读取教材 → 调用一个或多个 Skill

## 星数曲线

```mermaid
xychart-beta
    title "VeryMath/VeryMath-textbook-copilot 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `792325d3aa7c` · [字段定义](../../DATASET.md)*
