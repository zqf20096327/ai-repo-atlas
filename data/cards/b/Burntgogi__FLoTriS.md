# Burntgogi/FLoTriS

⭐ 3 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Burntgogi/FLoTriS) · 个人维护 · 中文 README

**面向本地 Qwen 推理服务器的三段式路由代理与代码验证引擎**

FLoTriS 是部署在本地 OpenAI 兼容推理服务器之前的代理，将推理控制分为三阶段：普通聊天走 Stage 1（T=1）保持原始速度；显式委派的编码/推理轮次走 Stage 2（T=2/自动 T=3），带工具输出压缩、重复循环检测与 JSON 参数修复；Stage 3 为独立调用的 flotris-apex 验证管线，对多文件 bug/PR 做三候选探索、反例测试合成与 Pareto CEGIS 自修复，在一次性临时 checkout 中运行，默认不改动仓库。需 Python 3.11+、pytest、git 及上游 Strata/兼容服务器（参考配置 2×RTX 3090 跑 IQ3_S 量化）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段路由：默认 T=1、委派轮次 T=2、错误恢复自动 T=3
- flotris-apex 三候选并行验证（base/super adapter/diverse），零模型重载
- 反例测试仅由 issue 与 pre-edit 仓库合成，配 CodeT 过滤丢弃幻觉测试
- 隔离临时 checkout 验证，--apply 前不改动实际仓库

## 适用场景

- 本地部署 Qwen 模型做日常聊天与 agent 调用的速度/精度分流
- 多文件 bug 修复与 PR 的独立验证与自修复
- 低显存消费级 GPU 上运行 3-bit 量化的循环推理工作流

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8:  Combines Stage 1 fast default routing (<code>T=1</code>), Stage 2 delegated loop shifting (<code>T=2/3</code>), and
> L45: ### Stage 1 · Fast Default Proxy (`flotris-proxy`, `T=1`)
> L56: ### Stage 3 · Independent `FLoTriS-APEX` Verification Engine (`flotris-apex` / `/fn-proxy/apex-repo-verify`)

## 星数曲线

```mermaid
xychart-beta
    title "Burntgogi/FLoTriS 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8067f0739380` · [字段定义](../../DATASET.md)*
