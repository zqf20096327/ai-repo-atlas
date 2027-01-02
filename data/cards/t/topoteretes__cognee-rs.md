# topoteretes/cognee-rs

⭐ 85 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/topoteretes/cognee-rs) · [官网](https://www.cognee.ai) · 组织维护

**给 AI 应用提供本地持久化记忆的 Rust 引擎**

以 Rust 实现的 AI 记忆引擎：把文本、文件、URL 摄入为可持久查询的知识图谱，提供 remember/recall/improve/forget 四动词记忆 API，CLI（cognee-cli）与 Rust 库 crate 两种使用形态，另有 JavaScript、Python、C、Java 四种语言绑定。默认特性集内嵌 SQLite、Ladybug（图）、LanceDB，无外部服务依赖；LLM 通过 OpenAI 兼容 API key 接入，embedding 可切换 ONNX/Ollama 本地运行。构建需 Rust 工具链、C/C++ 编译器、cmake 与 protoc。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四动词记忆 API（remember/recall/improve/forget）与会话级记忆作用域
- 默认全内嵌存储栈（SQLite+Ladybug+LanceDB），无外部服务
- OpenAI 兼容 LLM 接入，embedding 支持 ONNX/Ollama 本地运行
- JS/Python/C/Java 四种语言绑定共享同一实现

## 适用场景

- 给 AI Agent 添加跨会话的持久化记忆
- 把文档和 URL 构建成可检索的知识图谱
- 在本地设备上用小模型运行记忆管线

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: # Cognee-RS — Rust AI Memory
> L7: **On-device AI memory in Rust.** Turn raw text, files, and URLs into a
> L21: The four-verb **memory API** (`remember` / `recall` / `improve` / `forget`)

## 星数曲线

```mermaid
xychart-beta
    title "topoteretes/cognee-rs 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 77 --> 86
    line [78, 79, 80, 81, 82, 83, 85, 84, 85, 85]
```

2026-12-04 78 → 2027-01-02 85（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `d307b2565cba` · [字段定义](../../DATASET.md)*
