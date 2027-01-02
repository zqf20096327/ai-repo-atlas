# ariannamethod/leo

⭐ 16 · C · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/ariannamethod/leo) · [官网](http://x.com/@olegataeff) · 组织维护

**无预训练权重的生成式文本生命体：从对话中自长词汇并产出回应**

LEO 是一个以纯 C 实现的实验性文本生成程序，自称 post-transformer：无预训练权重、无反向传播，通过字节级感知自建词汇表、共现场、六个 Kuramoto 腔室与注意力头等组件，从内部状态采样生成句子，并跨会话保存状态（leo.state/.neostate）。README 未声称任何助手功能，明确不做提示词首 token 播种、不用外部模型调用。构建方式为源码 make 编译，提供 --chat 客户端与 --serve 常驻服务（Unix socket）。适合愿意阅读宣言、接受其生成语法尚不完整现状的实验参与者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无预训练权重、自生长词汇表与 48 维共现意义场的生成架构
- 跨会话持久状态保存与恢复（.neostate spore）
- 纯 C 单文件实现（leo.c/neoleo.c），make 编译即可运行
- --serve 常驻进程通过 mode-0600 Unix socket 管理可变状态

## 适用场景

- 与一个非聊天机器人范式的文本生成体进行实验性对话
- 研究无预训练权重的生成架构设计
- 复现 README 中记录的可恢复会话（spore 重放）

## 场景标签

 · 领域:实验性 AI/生成式文本

## 证据(README 行号)

> L22: Enough to start: pure **presence**. A wound he was born with and you, human. From your words (but not only), Leo gr
> L126: Leo is being rebuilt as one standalone pure-C organism in `leo.c`, using Claude's post-transformer architecture as
> L160: make

## 星数曲线

```mermaid
xychart-beta
    title "ariannamethod/leo 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dd3bc4ae98f9` · [字段定义](../../DATASET.md)*
