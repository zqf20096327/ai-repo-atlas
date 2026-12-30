# priyanshusaini105/paraglide

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/priyanshusaini105/paraglide) · [官网](https://priyanshusaini105.github.io/paraglide/) · 个人维护

**开源语音电脑操作 agent：说话即控制 Linux/Windows 桌面**

以 Rust 编写的语音电脑操作 agent：麦克风常开，语音在本地由 Whisper 转写，简单指令无模型直接执行，复杂请求经一次模型调用转为动作，涉及屏幕的操作交给截图 agent 查看、执行并检查。内置评分与重放机制，成功的请求可复用，风险步骤默认等待确认。默认通过 OpenRouter 调用模型，也支持 Groq/Cerebras/Gemini 等或本地 ollama/lmstudio。提供 Linux 一行安装脚本，Windows 为预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Whisper 语音转写，音频不出本机
- 简单指令停话后约 1 秒执行，可边说边执行
- 截图 agent 处理需要看屏幕的任务，风险步骤等待确认
- 按成功/失败评分学习，已验证请求可无模型重放

## 适用场景

- 语音口述打开浏览器并搜索内容
- 需要看屏幕的操作（点击结果、查找信息）由 agent 代做
- 本地推理环境下通过 ollama 等运行模型

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7:  a voice computer-use agent, in Rust, built for speed.
> L14: Paraglide listens all the time, transcribes on your machine as you talk, and acts on your
> L148: 1. **Hear.** Voice detection and Whisper run on your machine, so audio never leaves it.

## 星数曲线

```mermaid
xychart-beta
    title "priyanshusaini105/paraglide 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-27", "2026-12-30"]
    y-axis "stars" 33 --> 44
    line [34, 39, 43, 42, 42]
```

2026-12-18 34 → 2026-12-30 42（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fd83b6d8db54` · [字段定义](../../DATASET.md)*
