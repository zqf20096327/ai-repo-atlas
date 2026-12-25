# stoerr/CoDeveloperGPTengine

⭐ 19 · Java · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/stoerr/CoDeveloperGPTengine) · [官网](https://CoDeveloperGPTengine.stoerr.net/) · 个人维护

**让 ChatGPT 读写本地文件并执行本机动作的开发者辅助服务器**

以 OpenAI GPT actions 形式提供本地目录的读/写文件访问，并支持在本机执行预配置的动作（如构建与测试），供开发者在 ChatGPT 会话中分析代码、修改文件、运行构建测试。可作为 ChatGPT 插件或命令行聊天运行；作者声明项目已稳定并在其自身开发中日常使用。使用需付费 ChatGPT 账户以启用插件/GPT。与 AutoGPT 类自主执行方式不同，定位为会话中的人工协作流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 OpenAI GPT actions 提供本地目录读/写文件访问
- 支持在本机执行预配置动作（如构建与测试）
- 可作为 ChatGPT 插件或命令行聊天使用
- 单条消息可触发多个动作（如运行构建、修复错误并重试）

## 适用场景

- 在 ChatGPT 会话中让模型读取并讨论本地代码文件
- 让 AI 修改代码后在本机执行构建与测试
- 开发流程中以人工协作方式驱动 AI 完成多步操作

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L8: actions locally to support you in your development processes? Then this might be for you. The CoDeveloperGPTengine
> L10: for read or even write access to the files in the local directory it is started in.

## 星数曲线

```mermaid
xychart-beta
    title "stoerr/CoDeveloperGPTengine 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-18 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8047f43f457e` · [字段定义](../../DATASET.md)*
