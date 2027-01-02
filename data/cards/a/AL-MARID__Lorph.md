# AL-MARID/Lorph

⭐ 34 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AL-MARID/Lorph) · [官网](https://lorph-576d0.web.app) · 个人维护

**本地优先的多供应商 AI 聊天、深度研究与自治 Agent 平台**

React 19 + Node.js/Express 全栈应用，整合三种会话模式：标准多供应商流式聊天（支持本地文档 OCR/PDF/DOCX/XLSX 提取）、迭代式深度网络研究（分解查询、多源检索、生成带引用的回答）、权限门控的自治编码与浏览器 Agent（32 个工具、任务规划、低权限命令执行、工作区 diff 与回滚）。安全机制包括 AES 加密密钥库、SSRF 防护、审批分级。支持阿拉伯语 RTL 与英语 LTR 双语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 llmRouter 支持 5 种线格式，接入 6 家官方与 46 家预编目免费供应商（488 模型）
- 自治 Agent 含 32 个注册工具、审批门控、工作区 diff 与回滚
- 深度研究模式支持维基百科、YouTube 及 HTML 回退检索并合成带引用回答
- AES 加密密钥库、SSRF 防护与低权限命令执行等本地安全机制

## 适用场景

- 在本地统一管理多个 LLM 供应商并对比健康状态
- 让 Agent 在审批门控下执行编码任务并验证结果
- 做多来源检索的深度研究并生成带引用的报告

## 场景标签

`聊天机器人` `编码 Agent` `浏览器自动化` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Lorph is a full-stack, local-first AI platform combining **high-speed multi-provider chat**, **iterative Deep Web Re
> L22: |**Deep Research**|Telescope Toggle (`🔭`)|Explicit user-controlled multi-iteration research engine powered by `Deep
> L23: |**Autonomous Agent**|Agent Mode|Full local-first engineering runtime with task planning (`TaskGraph`), **32 regist

## 星数曲线

```mermaid
xychart-beta
    title "AL-MARID/Lorph 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-25 34 → 2027-01-02 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0d8bbd9ae511` · [字段定义](../../DATASET.md)*
