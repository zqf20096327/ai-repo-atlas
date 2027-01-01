# YanTianlong-01/sparrow

⭐ 30 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/YanTianlong-01/sparrow) · 个人维护 · 中文 README

**低内存本地推理引擎，让 16GB Apple Silicon Mac 运行 35B MoE 模型**

基于上游 Splash 1.9.3（Apache 2.0）衍生的本地推理引擎与零依赖 Web 聊天面板（panel/，默认英文可一键切换中文），针对 16GB 统一内存 Apple Silicon Mac 运行 Qwen4-35B-A3B。机制包括 Thin-KV NVNe 卸载、prefill/decode 内存借用、持久化 SSD 缓存（重启约 1 秒恢复会话）、MoE 专家缓存与推测解码，声称峰值内存 5.67–6.79 GB，提供与官方 Splash 的同预算基准对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 峰值内存 5.67–6.79 GB，96K–256K 上下文，日常应用可同时运行
- 持久化 SSD 缓存使引擎重启后约 1.0 秒恢复会话
- Thin-KV NVMe 卸载与 prefill↔decode 1:1 内存借用等低内存优化
- Web 面板默认英文、一键切换中文

## 适用场景

- 在 16GB Apple Silicon Mac 上本地运行 35B MoE 模型
- 不关闭浏览器/IDE 等日常应用的情况下做本地推理
- 处理长文档或代码库的本地对话场景

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: **Sparrow** is a low-memory local inference engine and Web UI specifically engineered for running **`Qwen4-35B-A3B`*
> L12: > - **Inference Engine**: Derived from **Splash** (Apache 2.0), currently synced to **`Splash 1.9.3`** (bringing Mi

## 星数曲线

```mermaid
xychart-beta
    title "YanTianlong-01/sparrow 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 32
    line [5, 10, 30]
```

2026-12-30 5 → 2027-01-01 30（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `65e8d149aa11` · [字段定义](../../DATASET.md)*
