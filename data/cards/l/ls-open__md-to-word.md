# ls-open/md-to-word

⭐ 26 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ls-open/md-to-word) · [官网](https://ls-open.github.io/md-to-word/) · 个人维护 · 中文 README

**把 Markdown 确定性编译为规范 Word 的工具与 MCP 服务**

以 Markdown 为源、纯文本 format.txt 为格式规则的确定性 docx 编译器，覆盖学位论文、学术论文、技术报告与公文场景。核心机制：输出 Word 原生 OMML 公式与动态目录域、三线表跨页重复表头、独立分节页码、29 套 CSL 参考文献、同平台逐字节一致产物；带精确行号的导入/导出门禁，便于 AI Agent 定位并自我修正。提供 CLI、Agent Skill（npx 安装）与 MCP 三种接入方式，不依赖 Pandoc 或 Office。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输出 Word 原生 OMML 矢量公式与动态目录域，支持二次编辑
- 29 套 CSL 参考文献样式，由 .bib 或 CSL-JSON 自动生成引文
- 同平台逐字节一致的确定性编译，便于 Git 差异比对
- 带精确行号的双向门禁，支持 Agent 按报错自我修正

## 适用场景

- 按学校规范把学位论文 Markdown 导出为规范 Word
- 期刊投稿时生成 APA/IEEE/Nature 等样式的参考文献
- 让 AI Agent 自动完成论文终稿的排版交付
- 技术报告需要目录、页眉页码独立分节时

## 场景标签

 · 领域:文档工具/学术写作

## 证据(README 行号)

> L13: 把 Markdown 确定性编译为规范 Word（`.docx`）。适用于学位论文、学术论文、技术报告、公文等多种场景，也是面向 AI Agent 设计的确定性排版引擎。
> L42: #### 2. AI 智能体（Claude Code / 终端 Agent）
> L53: #### 3. 桌面端 MCP（Claude Desktop / Cursor）

## 星数曲线

```mermaid
xychart-beta
    title "ls-open/md-to-word 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 27
    line [18, 19, 20, 22, 23, 24, 25, 26]
```

2026-11-28 18 → 2026-12-27 26（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d558878f2a82` · [字段定义](../../DATASET.md)*
