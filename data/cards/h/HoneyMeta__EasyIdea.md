# HoneyMeta/EasyIdea

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/HoneyMeta/EasyIdea) · [官网](https://www.honeymeta.com/easyidea/) · 组织维护 · 中文 README

**给研究生和科研人员的全流程 AI 科研工作台桌面应用**

基于 Electron 的 Windows/macOS 桌面应用，以本地文件夹为课题单位，提供选题思维导图、AI 编程与实验记录、LaTeX/Word 论文写作、文献检索与管理（OpenAlex、arXiv 等公开学术库）、投稿前自查、模拟审稿、组会 PPT 生成等模块。AI 助手可读写文件、运行命令、派出子 Agent 并行工作，每步任务自动 Git 存版本。模型可用自有 API Key 或官方账号服务；账号服务器不开源，期刊库、云端 PDF 解析等功能依赖服务器。采用 AGPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个模块内置 AI 助手，可直接改文件、运行命令并派出子 Agent 并行任务
- 投稿前自查脚本检查末位数字分布、Benford 定律、GRIM、重复图片等
- AI 修改以修订形式写入 Word 文档，可逐条接受或拒绝
- 科研 Claw 对话窗可脱离主窗口操作，支持飞书/钉钉机器人

## 适用场景

- 从研究方向出发让 AI 展开选题导图并检索文献
- AI 读论文 PDF 回答实验细节、复现代码并记录实验运行
- 写作时基于文献库生成带出处的回答与综述
- 投稿前生成自查问题清单并逐条起草审稿回复

## 场景标签

`AI 助手` `科研工具` `文档问答` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L20: EasyIdea 是给研究生和科研人员用的桌面应用，有 Windows 版和 macOS 版。在里面新建一个课题，就是在你电脑上建一个文件夹：代码、LaTeX 或 Word 稿件、参考文献 PDF、图表和幻灯片都存在这里。灵感、编
> L22: 模型可以用你自己的 API Key（OpenAI、Anthropic、Google Gemini、DeepSeek、本地的 Ollama，或任何 OpenAI 兼容接口），也可以注册 EasyIdea 账号，直接用我们提供的模型服

## 星数曲线

```mermaid
xychart-beta
    title "HoneyMeta/EasyIdea 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `850124a4bfbe` · [字段定义](../../DATASET.md)*
