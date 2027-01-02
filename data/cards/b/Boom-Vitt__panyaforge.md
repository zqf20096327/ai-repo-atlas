# Boom-Vitt/panyaforge

⭐ 27 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Boom-Vitt/panyaforge) · 个人维护

**本地 AI 共享记忆库：多客户端经 MCP 共用 GraphRAG 知识**

纯 Rust 编写的本地图谱记忆与数据工厂工具：收集本机各 AI 客户端会话存入 GraphRAG 记忆库，通过 MCP 服务器与 OpenAI 兼容 `/v1` API 供 Claude Code、Cursor、Codex、Gemini CLI 等客户端共用；支持泰英跨语言检索、`as_of` 时间回溯、MemShift 过期检测与 Self-Healing 清理；附带 Video-to-Skill、15 种训练数据导出格式与本地微调/部署命令。安装提供 macOS/Linux/Windows 一行脚本与 npm/npx。数据默认留在本机，服务绑定 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器（62 Tools）+ OpenAI 兼容代理（12 虚拟模型）供多客户端共享同一记忆库
- 泰↔英跨语言检索（147 概念组）与 `as_of` 记忆时间回溯
- Zero-LLM 的 Self-Healing Engine：健康评分、MemShift 过期检测、冲突捕获与 dry_run 默认
- Video-to-Skill：YouTube/SRT/录屏转为 SKILL.md，3D Living Cortex 分级 Lv.0–Lv.3

## 适用场景

- 让多个 AI 编码工具共用同一份本地记忆，切换应用不再重复交代上下文
- 管理本地 AI 知识的时效性，自动标记并修复过时记忆
- 把筛选后的会话与技能导出为微调数据集并本地训练

## 场景标签

`知识图谱` `Agent 记忆` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L15:  ไม่ใช่โมเดล AI Open-Weight ตัวใหม่ แต่คือ สมองกราฟกลาง (GraphRAG) + โรงงานปั้นความรู้/โมเดล ที่เขียนด้วย Rust ล้วน
> L53: พอพิมพ์ `panyaforge` ระบบจะเปิดหน้าเว็บ **`http://127.0.0.1:7860`** ให้อัตโนมัติในโหมด **Simple** ที่สะอาดตา (พร้อม
> L145: |`panyaforge mcp`|Run PanyaForge as a JSON-RPC stdio MCP server|

## 星数曲线

```mermaid
xychart-beta
    title "Boom-Vitt/panyaforge 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 29
    line [20, 28, 27, 27]
```

2026-12-28 20 → 2027-01-02 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1c091ffb8961` · [字段定义](../../DATASET.md)*
