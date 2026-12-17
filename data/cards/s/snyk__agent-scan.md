# snyk/agent-scan

⭐ 3,364 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/snyk/agent-scan) · 组织维护

**扫描本机 agent 组件的命令行安全工具，检测提示注入等风险**

Snyk 出品的 CLI 安全扫描器，自动发现本机安装的 agent 组件（harness、MCP 服务器、skills）并扫描提示注入、恶意载荷、敏感数据处理等安全风险，输出带风险评分的报告。自动发现 Claude Code/Desktop、Cursor、Gemini CLI、Windsurf 等多种 agent 的配置，覆盖系统/用户/项目/插件四级配置作用域。通过 uvx 或独立二进制运行，需设置 SNYK_TOKEN，免费档有每日用量限制。扫描 MCP 配置会执行命令或发起网络请求，建议在沙箱内运行。v0.5.x 已计划弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动发现 MCP 配置、agent 工具与 skills 并扫描安全风险
- 覆盖 Claude、Cursor、GitHub Copilot、Windsurf 等多款 agent 的跨平台配置路径
- 检测提示注入、工具投毒、恶意载荷、硬编码密钥等 14-15 类风险
- 独立二进制提供 GPG 签名校验与 SBOM

## 适用场景

- 安装第三方 MCP 服务器前评估其提示注入与恶意代码风险
- 审计本机各 agent 工具的 MCP 配置与 skills 安全状况
- 企业环境下批量盘点 agent 组件的安全风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L37: Agent Scan helps you discover all your installed agent components (harnesses, MCP servers, and skills) and scans th
> L114: - Auto-discover MCP configurations, agent tools, skills

## 星数曲线

```mermaid
xychart-beta
    title "snyk/agent-scan 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3242 --> 3367
    line [3252, 3256, 3260, 3266, 3270, 3273, 3276, 3277, 3282, 3284, 3287, 3290, 3292, 3302, 3307, 3312, 3314, 3316, 3329, 3331, 3332, 3337, 3338, 3340, 3350, 3357]
```

2026-11-18 3,252 → 2026-12-17 3,357（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `caa431d2053f` · [字段定义](../../DATASET.md)*
