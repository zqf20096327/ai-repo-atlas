# core5gaBssOss/core5gaBssOss

⭐ 3 · C++ · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/core5gaBssOss/core5gaBssOss) · 个人维护

**给电信开发者的 3GPP R19 5G 核心网/计费/BSS 开源 C++ 参考实现**

以 3GPP Release 19 OpenAPI YAML 为唯一来源生成北向 API 的 5G 核心网实现，覆盖 NRF/AMF/SMF/UPF 等控制面 NF、TS 32.290 CHF 计费（Gy/Sy/CAP）与 TM Forum 对齐的 BSS 服务，另含 React 运营控制台。AI 部分包括 NWDAF 分析与 CHF 配额建议（默认关闭），经 ONNX Runtime 进程内运行 classical 模型；LLM agent 在路线图中尚未实现。README 声明尚不可生产部署，列出阻断项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 5G 核心控制面 14 个 NF 已构建，HTTP/2 SBI + mTLS/OAuth2
- CHF 融合计费与 TMF620/632/651/654 BSS 服务
- NWDAF 分析与 CHF AI 配额建议经 ONNX Runtime 进程内运行（默认关闭）
- API 由 vendored 3GPP R19 YAML 生成，禁止手写 DTO

## 适用场景

- 搭建可追溯 3GPP 规范的 5G 核心网实验室环境
- 研究 CHF 在线计费与 TM Forum BSS 数据模型
- 为电信网络扩展 NWDAF 分析与异常检测流水线

## 场景标签

 · 领域:电信/网络基础设施

## 证据(README 行号)

> L17: A modular, standards-faithful 5G Core (5GC) and Charging (**CHF + Online Charging, Gy/CAP**) implementation in mode
> L49: - **AI:** NWDAF analytics, and AI-assisted quota sizing in the CHF (off by default), run in-process
> L50:  with ONNX Runtime. The model advises; a deterministic engine decides.

## 星数曲线

```mermaid
xychart-beta
    title "core5gaBssOss/core5gaBssOss 星数(近 3 点)"
    x-axis ["2026-10-26", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-10-26 4 → 2026-12-11 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `dcfd238095d8` · [字段定义](../../DATASET.md)*
