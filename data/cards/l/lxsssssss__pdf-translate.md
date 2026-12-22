# lxsssssss/pdf-translate

⭐ 78 · Python · MIT · 推送 2026-10-23 · [GitHub](https://github.com/lxsssssss/pdf-translate) · 个人维护 · 中文 README

**为 AI Agent 提供高保真 PDF 翻译技能：还原排版并自动审计**

一个以 Agent 技能形式分发的 PDF 翻译工具包：用 PyMuPDF 做结构探测，按两阶段流程（先提取条款树与数值、再模板化填装译文）约束 LLM 直译，禁止压缩或虚构条款；随后以 Playwright 无头渲染注入 JS 溢出探针检测跨页溢出，经 Chromium/Edge 输出全矢量可检索 PDF。内置 audit_pdf.py 做页数、矢量层、字体、条款编号与关键数值的逐页对比审计并生成并排对照图。面向需要交付严肃公文翻译的 Agent 用户，MIT 许可，Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段零幻觉流程：结构化契约抽取后模板化填装译文
- 浏览器 scrollHeight 溢出探针拦截跨页分页错乱
- audit_pdf.py 逐页审计页数/矢量层/条款编号/关键数值
- 提供 SKILL.md 接入多平台 Agent 助手的部署路径

## 适用场景

- 把工程标书、合同、证书翻译成中文并保持 1:1 排版
- 让 Claude Code/Cursor 等 Agent 自动完成 PDF 翻译闭环
- 对翻译后的 PDF 做页数、条款与数值的完整性审计

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: > **High-Fidelity Vector PDF Translation, Layout Reconstruction & Automated Audit Engine for AI Agents.**
> L41: **`pdf-translate`** 专为解决上述痛点而生，结合大模型精准语义提取与前端 CSS 矢量打印控制，确保翻译结果达到**正式出版与官方公文交付级标准**。

## 星数曲线

```mermaid
xychart-beta
    title "lxsssssss/pdf-translate 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 77 --> 93
    line [92, 82, 78, 78]
```

2026-11-23 92 → 2026-12-22 78（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5f6269c10015` · [字段定义](../../DATASET.md)*
