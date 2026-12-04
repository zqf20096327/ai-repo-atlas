# ThomasBirkmaier/ReqSeq

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/ThomasBirkmaier/ReqSeq) · [官网](https://thomasbirkmaier.github.io/ReqSeq-web/) · 个人维护

**给开发团队与 AI 编码代理的 spec 驱动需求工程工具**

需求以纯 Markdown 文件存于 Git 仓库，从需求、系统需求、验收标准到测试证据全程可追溯；AI 代理通过 CLI 或 MCP 服务器执行命令，工具按元模型报告每个元素缺失的内容（如缺少父需求或验收标准），JUnit XML 测试结果被记录为对应版本的证据。提供浏览器 Web UI、CLI、本地 HTTP API 与 MCP 四种入口，支持 ReqIF 导入导出、基线、变体，可导出为静态 HTML 发布。当前为 free to try，计划在 1.0 前以 source-available 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、API、MCP 与 Web UI 运行同一命令集
- 元模型完整性检查可接入 CI（--fail-on warning）
- 自动向 .claude/skills/ 与 .agents/skills/ 写入代理技能文件
- 支持 ReqIF 导入导出、基线与变体管理

## 适用场景

- 用 Claude Code 等编码代理把需求分解为规格、验收标准与测试
- 把需求追溯到 CI 中每次测试运行的证据记录
- 团队以 docs-as-code 方式在 Git 中评审与审批需求
- 导出 HTML 供无需工具的相关方阅读规格

## 场景标签

 · 领域:软件工程/需求管理

## 证据(README 行号)

> L3: Requirements engineering for agents and people: describe a need in plain words, and your agent breaks it down into s
> L22:  ReqSeq has four ways in that run the same commands with the same result: the web UI in your browser for you, the r
> L24: The AI agents section of the web UI's settings, or `reqseq workspace connect-agent --client <client>`, prints the s

## 星数曲线

```mermaid
xychart-beta
    title "ThomasBirkmaier/ReqSeq 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a804b808e328` · [字段定义](../../DATASET.md)*
