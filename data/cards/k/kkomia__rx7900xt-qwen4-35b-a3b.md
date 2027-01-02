# kkomia/rx7900xt-qwen4-35b-a3b

⭐ 3 · Python · 推送 2026-12-15 · [GitHub](https://github.com/kkomia/rx7900xt-qwen4-35b-a3b) · 个人维护 · 中文 README

**RX 7900 XT 20GB 本地部署 Qwen4-35B-A3B 的实测配置与基准**

记录在 AMD RX 7900 XT（gfx1100）上以自编译 Strata 引擎运行 Qwen4-35B-A3B 的部署配置：单槽、int8 KV、524288 上下文、MTP 投机解码，附五档标准服务读数（decode 约 170–185 tok/s）与多组 A/B 实验（环境开关、hipBLASLt 调优表、引擎版本）及原始结果 JSON。面向持有同卡希望本地推理该模型的用户；脚本路径与端口写死本机，250K 级 prefill 故障根因未解，>64K 不能称稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单槽 + int8 KV + 524288 上下文配置，五档标准服务读数 decode 169.6–184.8 tok/s
- 环境开关、hipBLASLt 调优表、引擎版本等多组 A/B 实验及原始结果文件
- 记录 250K prefill 未解故障与 Windows HIP 已知崩溃等边界

## 适用场景

- 在 RX 7900 XT 20GB 上本地部署大模型推理服务
- 参考调优表与开关组合复现该卡的吞吐表现

## 场景标签

`推理引擎` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Qwen4-35B-A3B on RX 7900 XT (20 GB)
> L8: `config/strata-batch-gsq.example.json`
> L149: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "kkomia/rx7900xt-qwen4-35b-a3b 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `0bf42492fc5b` · [字段定义](../../DATASET.md)*
