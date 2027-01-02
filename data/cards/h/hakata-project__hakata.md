# hakata-project/hakata

⭐ 4 · C# · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/hakata-project/hakata) · [官网](https://gethakata.com) · 个人维护

**使用自带 OpenAI 兼容 API Key 的开源跨平台桌面翻译器**

基于 .NET/Avalonia 的桌面文本翻译工具，用户自带 OpenAI 兼容端点与密钥（BYOK），无强制订阅或按词计费。功能包括全局热键快速翻译浮窗、每个插槽独立配置 provider·model 的路由、385 种语言与自动检测路由、术语表、备选译法与回译、长文本分块、语音输入与朗读、历史记录与费用统计。本地数据加密存储。提供 Windows/Linux/macOS 预构建包与源码运行方式；Linux 语音功能需安装 libasound2 与 libsndfile1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK：指向任意 OpenAI 兼容 /chat/completions 端点
- 多 provider 插槽与按层级的模型/推理力度路由
- 385 种语言、术语表、回译与备选译法
- 全局热键/双击复制触发的快速翻译浮窗与语音输入

## 适用场景

- 用已有的 API Key 在桌面端翻译文本
- 全局热键快速翻译选中文本
- 按场景为不同插槽分配不同价格档位的模型
- 用术语表保持领域词汇译文一致

## 场景标签

 · 领域:翻译/桌面工具

## 证据(README 行号)

> L1: Hakata — Desktop text translator for your own OpenAI-compatible API
> L8:  A desktop text translator that runs on your own provider: any OpenAI-compatible API, your key, your bill.
> L44: - **An OpenAI-compatible endpoint** - Opper or OpenRouter, the two this build is tested against, or any other `/cha

## 星数曲线

```mermaid
xychart-beta
    title "hakata-project/hakata 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `95e46a4fda1c` · [字段定义](../../DATASET.md)*
