# OICWS/Coscribe

⭐ 59 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/OICWS/Coscribe) · [官网](https://oicws.github.io/Coscribe/) · 个人维护 · 中文 README

**本地运行的办公室 AI 助手，生成并自检 Office 文件**

面向办公场景的本地助手：生成带原生图表、公式计算、修订与批注的真实 .docx/.xlsx/.pptx 文件，通过独立只读 reviewer 检查产出，大任务拆分给子 agent。内置供 AI 使用的浏览器（保留登录、填写表单、导出 CSV），重复工作可存为定时/事件触发的工作流。提供 Windows 免安装桌面版（Electron），也可从源码以 Web UI 运行；模型经 API key 接入，多档权限模式与审计日志控制 AI 行为。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成真实 Office 文件并逐页渲染自检结果
- 独立只读 reviewer 校验文档与脚本返回是否一致
- AI 可操作的内置浏览器，验证码/登录交还用户
- 对话可保存为定时或事件触发的工作流并输出报告

## 适用场景

- 让 AI 帮我做出销售报表、图表和演示文稿
- 自动处理 PDF 重排、编号与扩展
- 把重复的办公流程保存为定时自动任务
- 让 AI 用我的登录在浏览器里填表和整理文件

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local assistant for office work that checks what it makes.
> L6: Word, Excel, PowerPoint and PDF files, the web and your tools, on your own computer with only a model API key.
> L56:  Real <code>.docx</code>, <code>.xlsx</code> and <code>.pptx</code> with native charts, computed formulas, tracked 
> L74:  Anthropic, OpenAI and Gemini directly, any OpenAI-compatible API or Azure OpenAI, with presets for DeepSeek, Kimi,

## 星数曲线

```mermaid
xychart-beta
    title "OICWS/Coscribe 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-22", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 35 --> 61
    line [37, 38, 39, 38, 39, 40, 41, 59, 59]
```

2026-11-08 37 → 2026-12-07 59（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ae8a2541e567` · [字段定义](../../DATASET.md)*
