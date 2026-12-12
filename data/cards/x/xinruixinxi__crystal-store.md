# xinruixinxi/crystal-store

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/xinruixinxi/crystal-store) · [官网](https://xinruixinxi.github.io/crystal-store/) · 组织维护 · 中文 README

**面向本地 AI 记忆/私有知识检索的零依赖加密存储引擎**

由东营昕睿信息科技有限公司开源的纯 Rust 存储引擎（v0.5.0），含五个 crate 模块：crystal-db 统一门面（4 路 RRF 融合）、crystal-vault 加密 CRUD（XChaCha20-Poly1305 + SCRYP002 + 约 3ms 密码学销毁）、crystal-lsm 三层 LSM、crystal-hdc 4096-bit 超维语义层、crystal-ann RaBitQ/Vamana/ColPali ANN。以 473 KiB Python Wheel（Python 3.8–3.14）或 1.31 MB Windows 预编译单文件分发，支持 CLI 基准复现。限制：开源核心定位单机/边缘嵌入式，无内置 Raft 多副本与万次级 OLTP；密码学未做第三方独立审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 0 第三方 crate 的纯 Rust 实现，Python 零依赖 Wheel 约 473 KiB
- 块级加密 SCRYP002 与毫秒级密码学销毁（Crypto-Shredding）
- 4 路 RRF 融合：Vault + LSM + HDC + DiskANN 四通道统一检索
- 支持 .jsonl/.fvecs 外部向量直入与 verify_all() 全栈校验

## 适用场景

- 构建本地 AI 记忆与私有知识检索库
- 需要加密落盘与合规级销毁的企业文档存储
- 低内存/零显存环境下的大规模向量检索
- 多模态（ColPali）向量检索实验

## 场景标签

`RAG` `向量数据库` `Agent 记忆` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L28: 构建本地 AI 记忆与企业私有知识检索时，开发者往往被迫在两个极端间妥协：传统 HNSW 向量集群在千万级规模下吃掉 **128–256 GB 内存与高额 GPU 显存**；而明文 JSON/SQLite 无法防篡改、做不到合规级
> L30: **CrystalStore（晶体存储引擎 `v0.5.0`）** 由 **东营昕睿信息科技有限公司（Xinrui InfoTech Co., Ltd.）** 开源，以 **0 第三方 crate、仅 `473 KiB` Pyth

## 星数曲线

```mermaid
xychart-beta
    title "xinruixinxi/crystal-store 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ff763a9c2531` · [字段定义](../../DATASET.md)*
