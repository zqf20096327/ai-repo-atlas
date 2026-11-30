# nutriandrea/adobe-indesign-mcp

⭐ 54 · TypeScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/nutriandrea/adobe-indesign-mcp) · [官网](https://github.com/nutriandrea/adobe-indesign-mcp) · 个人维护

**让 AI agent 通过 MCP 控制 Adobe InDesign 排版文档**

Node.js 编写的 MCP 服务器，将 InDesign 操作封装为 199 个工具、35 个 handler，覆盖文本排版、图形、表格、样式、主页、导出、查找替换、XML 与数据合并等 DOM 能力，另附 10 个触发关键词自动加载的 AI 技能。连接方式分两段：服务器走 stdio，到 InDesign 的最后一跳按平台选择 UXP 插件、macOS JXA 代理或 Windows 进程内 COM。服务端经 npm 发布，一行 npx 启动；InDesign 仍在本机运行，请求不离开本机。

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

- 199 个工具、35 个 handler，工具数由 CI 测试钉死防漂移
- macOS UXP 插件/JXA 代理与 Windows COM 两种桥接路径
- 提供 mcp://tools/inventory 等资源供 agent 自发现工具
- 附带审美偏好建档、导出校验循环、Word 导入等 10 个技能

## 适用场景

- 从 CSV 批量生成上百页产品目录并导出 PDF
- 导入 Word 文稿并按样式映射排版出版
- 批量检查缺失字体与失效链接后导出 PDF/X
- 从模板与表格数据生成多版本设计稿

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: Automating Adobe InDesign has traditionally required ExtendScript, CEP panels, or UXP scripting. This project expos
> L118: │  Any AI Agent       │ ◄────────────────► │  indesign-nutria-mcp │ ◄───────────────► │  Adobe InDesign   │

## 星数曲线

```mermaid
xychart-beta
    title "nutriandrea/adobe-indesign-mcp 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 35 --> 55
    line [37, 38, 39, 40, 41, 36, 45, 47, 48, 49, 50, 51, 53, 54, 54]
```

2026-10-28 37 → 2026-11-30 54（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `70abcbe1a958` · [字段定义](../../DATASET.md)*
