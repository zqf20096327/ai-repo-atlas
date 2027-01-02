# YanXue54/Kept-R3

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/YanXue54/Kept-R3) · 个人维护 · 中文 README

**零依赖 Node.js 本地对话记忆与检索引擎，面向单机应用**

纯 Node.js（≥18）零 npm 依赖的本地对话记忆与检索栈：2D 微块 SSD 分页存储、双语 11 维排序、R3 物化视图（实体时间线、偏好账本、程序辅助校验）、ARVB 上下文预算（MIT 单独许可）。设计为类 SQLite 的同步嵌入式引擎，含 worker_threads 封装供多请求服务器使用；可选接入 OpenAI 格式 extractor/embedder，快速上手无需 API key。引擎主体为 PolyForm NC 1.0 非商业许可，商业使用需书面授权；附 33 页技术论文与 100K 轮基准存档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 npm 依赖纯 Node.js 实现，普通笔记本运行 10 万+ 轮对话
- SSD 微块分页存储与流式 K 路BM25 压缩
- ARVB 上下文预算模块单独 MIT 许可，附复现脚本 kept-eval
- R3 物化视图：实体时间线、偏好账本、程序辅助校验

## 适用场景

- 为桌面/CLI 应用添加本地长期对话记忆
- 在无 Docker/外部数据库/GPU 的环境下存储检索大规模聊天记录
- 复现 ARVB 上下文压缩的基准实验

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Zero-Dependency Local Conversational Memory & Retrieval Engine**
> L20: **Kept R3** is a **100% pure Node.js (`>= 18`), zero-npm-dependency** local memory & retrieval stack designed to ru
> L53: `KeptR3` is a **synchronous embedded local storage engine** (similar to SQLite) optimized for single-user desktop/C

## 星数曲线

```mermaid
xychart-beta
    title "YanXue54/Kept-R3 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `7bdbe7622af8` · [字段定义](../../DATASET.md)*
