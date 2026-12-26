# snyk/agent-scan

⭐ 3,396 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/snyk/agent-scan) · 组织维护

**扫描本机 agent 组件与 MCP 服务器的安全检测 CLI**

Snyk 出品的命令行安全扫描器：自动发现本机已安装的 agent 组件（harness、MCP 服务器、skills），检测 prompt injection、恶意载荷、硬编码密钥等风险项，v0.5.x 提供 15+ 风险类别、v0.6 起改为 14 类风险评分输出。扫描前需注册 Snyk 获取 API token，免费层有每日用量限制。通过 uvx 运行 Python 包或下载独立二进制，支持 Linux/Windows/macOS；扫描 MCP 配置会执行命令与外联请求，README 建议在沙箱内运行。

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

- 自动发现 Claude Code、Cursor、Windsurf、Gemini CLI 等 agent 的配置
- 检测 MCP 服务器与 agent skills 中的 prompt injection、恶意代码、密钥泄漏等风险
- 按系统/用户/项目/插件四种配置范围细分检测覆盖矩阵
- 发布资产含 SBOM、GPG 签名校验和与校验文件

## 适用场景

- 安装第三方 MCP 服务器前扫描其配置是否含注入或恶意载荷
- 排查本机多个 agent 工具安装的 skills 是否有凭据泄漏
- 企业内批量评估开发者的 agent 组件安全风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L37: Agent Scan helps you discover all your installed agent components (harnesses, MCP servers, and skills) and scans th
> L100: Both versions scan MCP servers, tools, prompts, resources, and skills, and automatically discover supported agent 

## 星数曲线

```mermaid
xychart-beta
    title "snyk/agent-scan 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3271 --> 3407
    line [3282, 3284, 3287, 3290, 3292, 3302, 3307, 3312, 3314, 3316, 3329, 3331, 3332, 3337, 3338, 3340, 3350, 3357, 3364, 3365, 3370, 3373, 3376, 3387, 3394, 3396]
```

2026-11-27 3,282 → 2026-12-26 3,396（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `51d97273d49d` · [字段定义](../../DATASET.md)*
