# dafarusd/Ultra-Agent-Release

⭐ 10 · HTML · 推送 2026-09-26 · [GitHub](https://github.com/dafarusd/Ultra-Agent-Release) · [官网](https://dafarusd.github.io/Ultra-Agent-Release/) · 个人维护

**在手机本地跑 LLM 的 Android agent，驱动真实应用**

面向 Android 用户的手机端 agent 应用：将 Qwen2.5 7B、Llama 3.1 8B、Gemma、Phi 等本地模型加载进手机内存，通过无障碍服务读取屏幕并执行点击、输入、滚动、导航等操作，断网仍可运行。内置确定性策略门控层，对每次工具调用做默认拒绝校验；涉及支付、发送、删除等提交类操作会暂停并请求用户确认。APK 约 8.4 MB，模型按需下载不打包；也可配置任意 OpenAI 兼容端点。安装需手动开启无障碍服务并勾选允许进入的应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 在手机端运行，飞行模式下仍可工作
- 通过 Android 无障碍树读取屏幕并驱动真实应用
- 确定性策略门控：每次工具调用经默认拒绝清单校验
- 提交类操作（支付/发送/删除）先暂停请求用户确认

## 适用场景

- 用语音指令让手机代为操作其他应用完成任务
- 在无网络环境下仍让 agent 在本机执行手机操作
- 观看一次演示后让 agent 记住并重放常用操作路径

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An Android agent that runs its own brain on the phone.**
> L7: Not a chat app with a cloud API behind it. A local LLM — Qwen2.5 7B, Llama 3.1 8B,
> L19: - **Drives any app you allow.** It reads the screen through Android's

## 星数曲线

```mermaid
xychart-beta
    title "dafarusd/Ultra-Agent-Release 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-29 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fe022c1fd297` · [字段定义](../../DATASET.md)*
