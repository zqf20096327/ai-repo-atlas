# vadimchernets/poly-duo

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/vadimchernets/poly-duo) · [官网](https://polyhelper.ai/duo) · 个人维护 · 中文 README

**让手机上自有 ChatGPT 与 Claude 应用一键同题作答并比对**

Poly Duo 是一个签名的 Apple Shortcut（附 Android 版应用）：向 ChatGPT 与 Claude 发送同一问题，两个模型各自作答后进行比对，产出核对后的结论。机制上通过链式调用两款应用自身发布的 App Intents 传递答案，无自建服务器、无需 API key，消耗用户自有订阅的消息额度。支持多语言版本，运行一轮约一分钟。限制：仅支持 iOS 18+，无法在应用内选择模型，锁定手机可能中断运行。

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

- 同一问题同时发给 ChatGPT 与 Claude 并自动比对两个答案
- 通过 Apple Shortcuts 链接两款应用自带的 App Intents，无服务器、无 API key
- Gmail 草稿协作模式：TASK/A/B/FINAL 四份草稿留档
- 提供 Duo/Trio 多语言签名快捷指令与源码构建脚本

## 适用场景

- 用手机对重要问题做双模型交叉核对
- 不买 API、只用现有 ChatGPT/Claude 订阅对比答案
- 在无电脑条件下用多个 AI 协作完成写作任务

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Poly Duo: one question, ChatGPT and Claude answer, then compare
> L97: Ask ChatGPT → Ask Claude, blind → compare.
> L101: **What it is, technically:** a signed Apple Shortcut that chains the Ask ChatGPT and Ask Claude App Intents; it ma

## 星数曲线

```mermaid
xychart-beta
    title "vadimchernets/poly-duo 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e0f18c7b99f4` · [字段定义](../../DATASET.md)*
