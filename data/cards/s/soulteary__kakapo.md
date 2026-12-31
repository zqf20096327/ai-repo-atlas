# soulteary/kakapo

⭐ 17 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/soulteary/kakapo) · [官网](https://zhuanlan.zhihu.com/p/2045645710469732284) · 个人维护 · 中文 README

**macOS 桌面翻译器：多服务商多模型多语言并行对比**

基于 Wails v3 + Go 的开源桌面翻译应用，对接 OpenAI 兼容 Chat Completions 接口，按「服务商×模型×目标语言」并行请求（并发上限 6）并展示结果供比较。API Key 存入 macOS Keychain，翻译历史本地持久化，支持 macOS say 命令朗读。仅提供 macOS 原生构建与打包；Linux 仅用于后端构建与测试，非 macOS 的 Keychain 为不持久化的兼容 stub。也可作为 Wails v3 桌面工程参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多服务商×模型×目标语言并行翻译对比（并发上限 6）
- API Key 存入系统 Keychain，不写入配置文件
- 针对 kimi-k2、deepseek-r1 等模型族自动调整参数
- 本地翻译历史持久化，支持搜索、清空与结果回放

## 适用场景

- 同时用多个模型翻译并横向对比译文质量与速度
- 高频多语言翻译的 macOS 桌面工具
- 参考 Wails v3 桌面应用工程实践

## 场景标签

 · 领域:翻译/桌面工具

## 证据(README 行号)

> L25: Kakapo 是一款开源桌面翻译应用，核心目标不是“调用一次模型给一个答案”，而是把翻译变成可比较、可回放、可迭代的工作流。
> L27: 它可以对接 OpenAI 兼容的 `Chat Completions` 接口，例如 Kimi / Moonshot、DeepSeek、OpenAI 或你自己的兼容服务；翻译时可同时启用多个服务商、多个模型、多个目标语言，并将结果并
> L8:  更聪明的跨语言桌面翻译器：多服务商、多模型、多目标语言并行对比，API Key 安全存入系统密钥链。

## 星数曲线

```mermaid
xychart-beta
    title "soulteary/kakapo 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `19345c5f2d67` · [字段定义](../../DATASET.md)*
