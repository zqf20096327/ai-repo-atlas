# ad-si/Detra

⭐ 6 · Rust · ISC · 推送 2026-12-03 · [GitHub](https://github.com/ad-si/Detra) · 个人维护

**面向开发者的全确定性 Qwen LLM 推理引擎：同一输入逐位复现输出**

用 Rust 编写的整数定点推理引擎，对 Qwen3.5 系列（0.8B/2B/4B，纯文本、关闭思考模式）实现输出为模型文件、提示与参数的纯函数：任意机器上 logits 与 token 逐位一致。机制包括全整数定点运算、带种子的整数采样、模型以转换后文件 SHA-256 标识、detra pull 在本机转换并校验哈希。限制为仅 CPU、速度慢于 GPU 引擎（自身给出与 MLX 的倍数数据）、不支持工具/图像/思考模式。附 OpenAI 兼容本地聊天服务器与跨架构验证目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整数定点运算（无浮点），同一输入在任意机器/构建/目标上逐位复现输出
- detra pull 从 Hugging Face 拉取固定版本检查点并校验 SHA-256，转换本身亦为整数运算
- detra serve 提供 OpenAI 兼容 API 与 --record 请求日志（含模型哈希，可复现重放）
- make verify 系列在 x86-64/WASM/Miri/Docker 模拟大端等目标上比对 golden 摘要

## 适用场景

- 需要他人可逐字节复现的评测与研究结果
- 第三方验证某个回复确实由指定模型产生
- 分布式系统或区块链场景下多机对推理结果达成逐位一致
- 以本地 OpenAI 兼容后端接入 Open WebUI 等聊天前端

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L3: Fully deterministic bit-exact LLM inference engine written in Rust.
> L106: cargo install detra
> L151: detra serve                # http://127.0.0.1:8080/v1

## 星数曲线

```mermaid
xychart-beta
    title "ad-si/Detra 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-11-29 3 → 2026-12-10 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `69a0d3e6a6c6` · [字段定义](../../DATASET.md)*
