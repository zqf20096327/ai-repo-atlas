# NeelM0906/Mference

⭐ 161 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://mference.app/) · 个人维护

**面向 Apple silicon Mac 的本地隐私 AI 助手**

运行在 Mac 上的开源 AI 助手应用：本地索引并检索文件内容、扫描收据与文档图像、转录会议并标注说话人、起草邮件回复、管理日历与提醒事项、支持带编号来源的联网搜索（内置 SearXNG）。首次启动按内存推荐模型（8GB 推荐 Pico 3.7B，16GB 推荐 Mezzo 12B），可选 15B/30B/35B 模型，模型文件经 GGUF 格式下载到本地。提供 .app 安装包与含模型的离线安装包，开发者可用 Swift/Xcode 从源码构建。需 macOS 26 及以上、Apple silicon、至少 8GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地文件语义检索，回答附带来源文件与可核对引文
- 内置 SearXNG 联网搜索并输出编号来源
- 会议转录、邮件起草、日历与提醒事项集成
- 按内存分级的本地模型选择（3.7B 至 35B，GGUF 格式）

## 适用场景

- 在本地搜索文件内容并核对答案来源
- 离线转录会议并生成决策与行动项
- 起草邮件回复后人工审阅再发送
- 断网环境下使用离线安装包运行助手

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5:  Truly private AI, on your Mac.
> L7:  Mference runs the assistant on your Mac. You choose which folders to index,
> L40:  model stay on your Mac.

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 129 --> 135
    line [130, 131, 133, 134, 133, 132, 133, 133]
```

2026-12-05 130 → 2027-01-02 133（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ef6e521e9f3a` · [字段定义](../../DATASET.md)*
