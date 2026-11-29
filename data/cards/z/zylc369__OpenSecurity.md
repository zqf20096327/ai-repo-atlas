# zylc369/OpenSecurity

⭐ 89 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/zylc369/OpenSecurity) · 个人维护 · 中文 README

**安全分析 Agent 平台：LLM 端到端执行逆向与漏洞审计**

构建于 OpenCode 框架之上的安全分析平台：给定文件、源码或 URL，LLM Agent 自主编排工具链（IDA Pro headless、Frida、apktool、Playwright 等），完成信息收集、分析规划、工具执行与报告产出。覆盖二进制逆向、移动端、Web 安全、AI 应用安全、密码学五个领域，另设知识库/记忆库/反思/无人值守等机制支撑长任务。2.0 版本对硬件有要求（建议内存 32GB+），尚未合并进 master。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个安全领域 Agent + 4 个辅助 Agent（检索、侦察、记忆、反思评审）
- 无人值守机制：空闲注入恢复消息，长任务不需人盯
- 本地运行三个模型（BGE-M3/Reranker/GLM-OCR，约 7.6GB），可卸载为远程推理节点
- IDA 操作走 idat headless + IDAPython 脚本，不直接操作 GUI

## 适用场景

- 让 LLM 无人值守地解 CTF 题目并产出解题报告
- 对 APK/二进制做反编译与漏洞挖掘
- 对 URL 或源码做 Web 漏洞审计
- 沉淀个人安全分析方法论到可检索的知识库/记忆库

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: OpenSecurity 让 LLM 端到端地完成一次安全分析：拿到一个目标（文件、源码或 URL），自己编排工具链（IDA Pro、Frida、apktool、浏览器……），一步步推进，最后产出一份可验证的报告。不是问一句答一句
> L65: - **AI 编排层**：Agent prompt（何时调用什么工具、如何推理），由 LLM 执行

## 星数曲线

```mermaid
xychart-beta
    title "zylc369/OpenSecurity 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-26", "2026-11-29"]
    y-axis "stars" 80 --> 90
    line [81, 82, 83, 81, 85, 86, 89, 89]
```

2026-10-27 81 → 2026-11-29 89（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `33c96cf2b922` · [字段定义](../../DATASET.md)*
