# tech-leads-club/agent-skills

⭐ 7,315 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/tech-leads-club/agent-skills) · [官网](https://agent-skills.techleads.club) · 组织维护

**面向专业 AI 编码 agent 的安全校验技能注册表**

由 Tech Leads Club 维护的技能（skills）注册表与 CLI：技能以 SKILL.md 加模板和参考文档形式打包，用于给 AI 编码 agent 扩展工作流与专业知识。通过 npx 交互式向导按类别浏览、筛选并安装到 20 余个支持的 agent，安装方式支持复制或符号链接、全局或项目级作用域，下载内容本地缓存支持离线使用。安全机制包括 CI/CD 静态分析、lockfile 与内容哈希、发布前 Snyk Agent Scan 扫描。另提供 MCP 服务器，向 agent 暴露目录搜索与按需读取工具。软件为 MIT，技能文件为 CC-BY-4.0，第三方技能保留原许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式 CLI 向导：选择技能、目标 agent、安装方式（复制/符号链接）与作用域
- 安全流水线：CI/CD 静态分析、lockfile 完整性、内容哈希、Snyk Agent Scan 发布前扫描
- MCP 服务器提供 list/search/read/fetch 四类工具，渐进式披露技能目录
- 下载技能缓存于 ~/.cache/agent-skills/，支持离线使用

## 适用场景

- 给我的编码 agent 安装安全审核过的技能扩展
- 为团队统一管理多个 AI 编码工具的技能配置
- 通过 MCP 让 agent 自主检索和加载技能文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21:  The secure, validated skill registry for professional AI coding agents
> L35: Skills are packaged instructions and resources that extend AI agent capabilities. Think of them as **plugins for yo
> L52: ## 🤖 Supported Agents

## 星数曲线

```mermaid
xychart-beta
    title "tech-leads-club/agent-skills 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 7209 --> 7324
    line [7218, 7222, 7225, 7230, 7232, 7237, 7242, 7244, 7242, 7243, 7257, 7264, 7269, 7272, 7274, 7278, 7282, 7292, 7294, 7297, 7298, 7302, 7307, 7311, 7315]
```

2026-11-27 7,218 → 2026-12-26 7,315（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `20935be8c180` · [字段定义](../../DATASET.md)*
