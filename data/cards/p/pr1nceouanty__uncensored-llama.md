# pr1nceouanty/uncensored-llama

⭐ 52 · 推送 2026-12-21 · [GitHub](https://github.com/pr1nceouanty/uncensored-llama) · 个人维护

**通过 API 提供无审查/abliterated 模型的服务，供直接调用生成**

Abitmodels 提供 uncensored、abliterated 模型的 API 访问：注册账号生成 API key，从模型目录选择模型，发送 chat/completions 请求读取响应。模型权重层面移除了拒绝行为，声明无对齐过滤、无拒绝输出、无需提示级越狱。模型族包含 Uncensored LLaMA、Abliterated Mistral 及未过滤社区检查点。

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

- chat/completions API 访问模型目录
- 权重层面移除拒绝行为，无需越狱提示
- 模型族覆盖 LLaMA 与 Mistral 的 abliterated 版本及社区检查点

## 适用场景

- 调用无审查模型进行文本生成对话
- 从模型目录选择 abliterated 模型接入应用

## 场景标签

`聊天机器人` `模型量化` · 领域:对话与助手

## 证据(README 行号)

> L5: Access uncensored, abliterated models via the API at Abitmodels.
> L9: 3. Send a `chat/completions` request with your key

## 星数曲线

```mermaid
xychart-beta
    title "pr1nceouanty/uncensored-llama 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 17 --> 55
    line [20, 32, 52]
```

2026-12-21 20 → 2026-12-24 52（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e82d2b0ef692` · [字段定义](../../DATASET.md)*
