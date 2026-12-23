# ai-screams/HwpForge

⭐ 20 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ai-screams/HwpForge) · [官网](https://ai-scream.ai/HwpForge/) · 个人维护

**用代码与 AI agent 生成、编辑、转换韩文 HWP/HWPX 文档的 Rust 库**

纯 Rust 编写的开源库，用于程序化控制韩文 HWPX 文档（KS X 6101，ZIP+XML），支持 한글 2014–2025 各版本格式的读写、HWP5 读取并自动转换、Markdown 与 HWPX 双向转换、JSON round-trip 编辑、样式模板与 PDF 导出（依赖排版缓存）。提供三种入口：Cargo 库、Hammer CLI、Tongs Python 绑定（abi3 wheel，零运行时依赖），以及 Vise MCP Server（Beta，19 个工具）供 Claude Code、Codex CLI、Cursor 等 MCP 客户端直接调用。CLI 从源码安装需 Rust 1.92+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown↔HWPX 双向转换与无损 JSON round-trip 编辑
- MCP Server 提供 19 个工具供 AI agent 原生调用（Beta）
- HWP5（.hwp）读取并自动转换为 HWPX，带转换损失确认机制
- CLI/Python/MCP 三入口共享 ops 运算层，支持 --json 机器可读输出

## 适用场景

- 让 AI agent 通过自然语言生成韩文公文格式 HWPX 文件
- 将存量 .hwpx 文档转为 Markdown 供 LLM 读取分析
- 程序化批量填充韩文表单（누름틀字段）
- Rust/Python 项目中读写 HWPX 并保留样式

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L35: HwpForge는 HWPX 문서(ZIP + XML, KS X 6101)를 다루기 위한 **오픈소스** 순수 Rust 라이브러리입니다. 한국에서 가장 많이 사용되는 워드프로세서인 Hancom 한글의 최신 포맷
> L116: > **AI-first 설계**: CLI는 AI agent(Claude Code 등)가 주 사용자입니다.
> L121: ### 🗜️ Vise — MCP Server (Beta)로 AI가 직접 한글 문서를 다루다

## 星数曲线

```mermaid
xychart-beta
    title "ai-screams/HwpForge 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-24 20 → 2026-12-23 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a64e53676a11` · [字段定义](../../DATASET.md)*
