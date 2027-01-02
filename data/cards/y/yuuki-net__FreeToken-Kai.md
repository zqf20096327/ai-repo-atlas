# yuuki-net/FreeToken-Kai

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/yuuki-net/FreeToken-Kai) · 个人维护 · 中文 README

**本地 LLM 推理引擎 fork：消费级 GPU 自动调参跑大 MoE 模型**

FlashML-org/FreeToken 的非官方 fork（Apache-2.0，未合并归属），核心是在上游推理引擎上加浏览器控制台与基准测试：对当前 PC 与模型逐一试参数（专家内核、KV cache、prefill、MTP、上下文长度等），将测得最快的配置存为启动 profile。改动覆盖双消费卡分层流水（无需 NCCL/P2P）、Q2_0 GGUF 专家读取、Turing（sm_75）修复、CPU 视觉塔与磁盘专家仓。从源码安装，CUDA 内核首次使用时 JIT 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器基准逐项测参，一键生成启动 profile，免学 ft serve 旗标
- 双消费级 GPU 分层运行，无需 NCCL 与 P2P（--pp-size 2）
- Turing（sm_75，RTX 20 系）修复与支持
- 控制台含仪表盘、专家路由热图与局域网远程查看

## 适用场景

- 在单张 12 GB 显卡上运行 125B MoE 模型
- 不想逐个学习推理引擎旗标、让基准自动选参
- 在 RTX 20 系 Turing 卡上排查并修复上游报错
- 通过网页控制台监控生成速度与显存占用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: how they trade against each other on your card. Now a benchmark in the browser measures your PC
> L154: **Benchmark** measures this PC with the model and picks the flags from the numbers. It first runs
> L196: Upstream FreeToken serves one model on one GPU, on Ampere (RTX 30 series) or newer. Underneath the

## 星数曲线

```mermaid
xychart-beta
    title "yuuki-net/FreeToken-Kai 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-14", "2026-12-22", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-03 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ab5918f6f938` · [字段定义](../../DATASET.md)*
