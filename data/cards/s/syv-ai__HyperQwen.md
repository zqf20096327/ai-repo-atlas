# syv-ai/HyperQwen

⭐ 2,851 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/syv-ai/HyperQwen) · 组织维护

**在消费级 GPU 上用 vLLM 部署大型 Qwen 模型的服务方案**

面向自己拥有 GPU 的用户，提供在单张 24 GB 显卡上运行 Qwen3.8-27B 的部署方案：本质是对固定版本 vLLM 的补丁系列加模型准备管线（重量化头、校准草稿词表、从 prompt 中推测解码），附带基准测试与实测数据。通过 Docker Compose 提供 single 与 batch 两种预设模式，暴露 OpenAI 兼容 API 并带密钥认证。默认端口仅绑定 127.0.0.1，需显式配置密钥后才能对外暴露。多 GPU 支持 TP=2/TP=4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对固定 vLLM 版本的补丁系列加模型准备管线（requant、draft 词表）
- Docker Compose 两种预设模式：single（单用户聊天）与 batch（高并发 API 后端）
- OpenAI 兼容 API 并支持密钥认证，默认仅绑定本地回环地址
- 提供基准测试 harness，用户可在自己 GPU 上复现并提交实测报告

## 适用场景

- 在自己的 24 GB 消费级显卡上本地运行 27B 级 Qwen 模型
- 为应用搭建高并发 OpenAI 兼容推理 API 后端
- 在单一 GPU 上服务少量用户的聊天场景
- 对不同 GPU 卡型复现吞吐与质量基准并上报数据

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L18: **Today:** Qwen3.8-27B on a single 24 GB
> L25: really is, under the serving setup, is a patch series against a pinned vLLM plus
> L49: The model needs one card with 24 GB or more, or two cards together: on 16 GB or smaller cards, see

## 星数曲线

```mermaid
xychart-beta
    title "syv-ai/HyperQwen 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2143 --> 2917
    line [2207, 2615, 2655, 2685, 2691, 2696, 2709, 2721, 2731, 2742, 2753, 2762, 2771, 2778, 2785, 2790, 2793, 2799, 2808, 2814, 2820, 2823, 2831, 2841, 2848, 2853, 2851]
```

2026-11-07 2,207 → 2026-12-07 2,851（+644）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e736286eab85` · [字段定义](../../DATASET.md)*
