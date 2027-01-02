# panda-z519/colab-gpu-console

⭐ 13 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/panda-z519/colab-gpu-console) · 个人维护 · 中文 README

**调度 Colab GPU 并以 OpenAI 网关统一部署 LLM 的控制台**

面向 Google Colab GPU 实例的调度与部署控制台：支持最多 5 个 Google 账号的机器池编排、6 种 GPU 机型显存匹配预检、llama.cpp/vLLM-Omni 等多引擎多模态部署，并聚合为统一 OpenAI /v1 路由网关。内置双保险保活、按账号 CU 算力止损上限、已有实例纳管、网页配置向导与在线热更新。提供 Docker Compose 一键运行；需遵守 Colab 平台条款，账号额度与合规风险由使用者承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号（最多 5 个）机器池编排与 6 机型显存严格匹配预检
- 统一 OpenAI /v1 网关：按 model 自动路由 chat/images/videos 并负载均衡
- 双保险保活、云端实例纳管与按账号 CU 止损
- 网页向导零命令行配置，支持令牌鉴权与日志脱敏

## 适用场景

- 把多账号 Colab GPU 聚合成一个 OpenAI 接口给本地客户端用
- 给 Colab 实例设置保活和 CU 消耗上限防止超额扣费
- 在网页上按显存自动匹配模型一键抢卡部署
- 跨设备通过反代或 FRP 访问自己的推理网关

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L7: **面向 Google Colab GPU 算力实例的多账号并发调度、按机器独立自检、大语言/生图/生视频多模态异构部署、统一 OpenAI 路由网关、按账号 CU 算力止损保护、双保险保活与全链路可观测网页控制台（v6.4）**
> L20: - **多账号池编排（1 账号 1 台机器 · 最多 5 账号 = 5 台机器）+ 统一多模态 OpenAI 网关**：每个新增 Google 账号独立隔离 `HOME` 沙箱（会话/keyring/SSH 密钥/独立 GCP P

## 星数曲线

```mermaid
xychart-beta
    title "panda-z519/colab-gpu-console 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 13
    line [5, 10, 12, 12]
```

2026-12-30 5 → 2027-01-02 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `99616e7266ca` · [字段定义](../../DATASET.md)*
