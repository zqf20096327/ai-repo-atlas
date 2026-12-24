# cloneisyou/HEVEC

⭐ 21 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/cloneisyou/HEVEC) · [官网](https://clone.is) · 组织维护

**同态加密向量数据库：在密文上直接做相似度检索**

基于 MLWE 格上加密方案的向量数据库，服务器端仅存储密文向量、处理密文查询，客户端持有密钥并解密分数；支持 IP/L2/COSINE 度量、top-k 检索与 PIR 私有取回 payload，提供 Python（pybind）与 Node.js 两套绑定及 HTTP/TCP 传输的独立服务端。面向个人 AI agent 与长期记忆系统等需要在服务器上检索私有嵌入的场景。构建需 CMake、C++20 工具链与 OpenSSL 开发头文件，README 引用 arXiv 论文作为方法出处。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户端-服务器全程密文：服务器不见明文向量、查询与分数
- README 报告百万级加密向量约 187ms 查询，无需可信硬件
- 支持 PIR 模式取回 payload，服务器无法得知访问索引
- 提供 Python 与 Node.js 双绑定及可独立启动的 HTTP 服务端

## 适用场景

- 个人 AI agent 的长期记忆检索，服务器不可见明文嵌入
- RAG 场景下对私有文档向量做加密检索
- 需要隐私保护的向量相似度搜索服务部署

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L26: **HEVEC** is a vector database built on **homomorphic encryption (HE)** that enables:
> L45: It allows personal AI agents (e.g., OpenClaw-style copilots, long-term memory systems) to retrieve relevant context
> L114: - CMake ≥ 3.21, C++20 toolchain with OpenMP and OpenSSL dev headers (clang‑17/llvm from `server/conda/HEVEC-dev.ym

## 星数曲线

```mermaid
xychart-beta
    title "cloneisyou/HEVEC 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-20 21 → 2026-12-24 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `caaad6423ae1` · [字段定义](../../DATASET.md)*
