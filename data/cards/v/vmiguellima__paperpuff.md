# vmiguellima/paperpuff

⭐ 11 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/vmiguellima/paperpuff) · [官网](https://paperpuff.me) · 个人维护

**为求职者本地定制、预览与导出针对不同职位的简历**

基于 Tauri v2 + React + Rust 的 macOS/Windows 桌面应用：从已有 PDF/DOCX/TXT 简历预填主档案，针对职位描述生成定制版 CV，带事实校验层（Rust grounding 层将每条经历锚定到已验证档案 ID，阻止编造并透明列出缺失要求），支持双栏实时编辑与矢量 PDF 导出，内置申请进度追踪器。AI 后端可选 ChatGPT 登录、OpenAI/Anthropic/Gemini API、Ollama 等本地端点，或零联网离线匹配器；数据本地加密存储，密钥存于系统凭据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 严格反幻觉 grounding：条目锚定档案 ID 并输出缺失职位要求报告
- 多种 AI 后端可切换，含零联网 Built-in Offline Matcher
- 模板可视化定制与 AI 模板生成，带 WCAG 2.1 AA 对比度检查
- 1:1 矢量 PDF 导出与申请追踪器（状态/快照/备注）

## 适用场景

- 针对每个职位定制简历而不编造经历
- 从现有 PDF/DOCX 简历一键预填档案
- 记录各岗位投递状态与对应简历快照
- 在离线/隐私优先环境下生成简历

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5:  A calm, local-first desktop app for tailoring CVs to job vacancies - without ever inventing qualifications or exper
> L48: - **1-Click Sign in with ChatGPT (No API Key Needed)**: Connect your existing ChatGPT Plus or Pro plan directly in 
> L51: - **Strict Anti-Hallucination Grounding**: A deterministic Rust grounding layer (`src-tauri/src/ai/grounding.rs`) a

## 星数曲线

```mermaid
xychart-beta
    title "vmiguellima/paperpuff 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 12
    line [3, 4, 6, 7, 8, 9, 10, 11, 11]
```

2026-12-07 3 → 2026-12-25 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f287f3fbec7e` · [字段定义](../../DATASET.md)*
