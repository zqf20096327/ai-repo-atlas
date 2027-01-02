# SiO-2/kvcloak

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/SiO-2/kvcloak) · 组织维护

**LLM KV-cache 隐私攻击与防护的研究实现库**

NDSS 2026 论文的官方实现，包含三类 KV-cache 隐私攻击（反演、碰撞、注入）与防护机制 KV-Cloak 的完整工作流：生成 KV-cache、运行攻击评估、基准测试防护开销。面向安全研究者，用于评估与缓解推理缓存泄露用户输入的风险。攻击脚本需通过 --i-understand-risks 或环境变量显式确认才能运行，内置负责任使用声明与路径/模型名校验工具。配置以 Llama-3.2-1B 为预生成示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类攻击实现：Inversion/Collision(+)/Injection，附攻击编排器
- 防护机制 KV-Cloak，含融合实现与 AES、DP 基准对比脚本
- 预置 Llama-3.2-1B theta 配置与三份评测数据集
- 攻击脚本需显式风险确认标记方可运行

## 适用场景

- 复现论文中的 KV-cache 反演/碰撞/注入攻击实验
- 评估自有 LLM 推理服务的缓存泄露风险
- 测试 KV-Cloak 防护的准确率降低与延迟开销

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L7: Official implementation of **"Shadow in the Cache: Unveiling and Mitigating Privacy Risks of KV-cache in LLM Inferen
> L25: KV-CLOAK is a privacy-preserving protection mechanism for Key-Value (KV) caches in Large Language Model (LLM) infer

## 星数曲线

```mermaid
xychart-beta
    title "SiO-2/kvcloak 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-31", "2027-01-02"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-12-04 23 → 2027-01-02 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8fa5eed8731f` · [字段定义](../../DATASET.md)*
