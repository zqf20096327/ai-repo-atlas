# actual-computer/actual-cpp

⭐ 79 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/actual-computer/actual-cpp) · [官网](https://actual.inc) · 组织维护

**为 Actual 客户端提供推理引擎的 llama.cpp 分支**

actual-cpp 是 Actual Computer 维护的 llama.cpp 分支，作为 Actual 客户端在 Mac、DGX Spark 和消费级 NVIDIA 显卡上运行的推理引擎。仓库保留上游全部提交及原始哈希，定期合并上游；在 llama.cpp 基础上增加 NVIDIA 与 Apple GPU 上的 GEMM/flash attention 内核、共享 KV 缓存多序列处理、actual-server 服务端功能（推测解码、严格内存适配、/v1/responses 存储等）及 toks 分词器集成。分发方式为随 Actual 客户端安装脚本，或从源码用 cmake 构建，官方说明本仓库无预编译二进制与 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保留上游全部提交原始哈希，双向合并与 cherry-pick，FORK.md 由 CI 校验差异清单
- 新增 NVIDIA（DGX Spark/RTX Blackwell）与 Apple GPU（含 M5 tensor API）的 int8/f16 GEMM 与 flash attention 内核
- actual-server 提供 --fit-strict 严格内存适配、--spec-auto 推测解码与 /v1/responses 接口
- toks 分词器服务 BPE/WordPiece/Unigram 词表，加载时与 Hugging Face 校验

## 适用场景

- 通过 Actual 客户端在本地跑 OpenAI 兼容 API 并管理模型
- 在 Apple silicon 或 NVIDIA 显卡上从源码构建带定制内核的 llama.cpp 推理服务
- 需要长上下文多序列批量解码的服务端部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **The inference engine inside the Actual client.**
> L9: actual-cpp is Actual Computer's fork of llama.cpp. It is the engine the Actual
> L87: On top of upstream llama.cpp. FORK.md is the complete list: every entry with its switch, its tests and its

## 星数曲线

```mermaid
xychart-beta
    title "actual-computer/actual-cpp 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 65 --> 80
    line [66, 71, 72, 78, 79, 79]
```

2026-12-20 66 → 2027-01-01 79（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2a90eaeb8814` · [字段定义](../../DATASET.md)*
