# BocchiChan1/obsidian-llm-wiki-os

⭐ 5 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/BocchiChan1/obsidian-llm-wiki-os) · 个人维护

**把 Obsidian 知识库改造成带本地 AI 检索与安全护栏的知识管理架构包**

面向 Obsidian 用户的架构蓝图与启动套件：提供 000.Inbox~900.maintenance 通用文件夹分类法（PMEST v2 命名规则）、18 个零遥测插件与 13 个 CSS 片段、9 层 Git 密钥安全扫描门（gscan）、非破坏性覆写既有仓库的 repatch 脚本与 --tier 分级。AI 部分：0-AI 外链 RAG（Python+Go）、Groq→Cerebras→OpenRouter→Gemini→Ollama 免 API 级联、可选本地 3-Model CoT、Rust/Go/Node/Python 四语言内核。文档含英文与韩文版本，平台覆盖 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 层 Git 安全门：Gitleaks/TruffleHog/osv-scanner 等多层密钥扫描
- Free-API 级联（Groq→Cerebras→OpenRouter→Gemini→Ollama），零 VRAM 路径
- PMEST v2 文件夹分类法与 2 层 CLI 章程（VAULT.md + 6 个 CLI 覆盖层）
- 18 个零遥测 Obsidian 插件与非破坏性既有仓库 repatch、原子回滚

## 适用场景

- 把现有 Obsidian 仓库升级为结构化知识库并接入本地/免费 API 的 RAG 检索
- 公开发布仓库前用 gscan 多层扫描密钥与敏感信息
- 以 AI 编码代理（Claude/Cursor 等）协作维护知识库时加防护栏

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L17: - **0-AI Quality-Ranked Outlink RAG v3 (Python + Go) & Zero-VRAM Free-API Cascade (`v3.3.0` NEW)**: Shipped `912-00
> L27: > A public, ready-to-adopt architecture blueprint and starter kit for turning any fresh or existing Obsidian knowle
> L30: > - **For Non-Developers & Knowledge Designers**: Understand the entire architecture and knowledge taxonomy right a

## 星数曲线

```mermaid
xychart-beta
    title "BocchiChan1/obsidian-llm-wiki-os 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-26 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `310668f3dda2` · [字段定义](../../DATASET.md)*
