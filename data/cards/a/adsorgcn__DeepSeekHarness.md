# adsorgcn/DeepSeekHarness

⭐ 25 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/adsorgcn/DeepSeekHarness) · [官网](https://dsh.ilang.guide/) · 组织维护 · 中文 README

**面向 DeepSeek Harness 用户的工具包：本地记忆、教程、一键安装与技能库**

iLang 开发、面向 DeepSeek Harness 用户的开源工具包（基于 iLang 与 Mem-Forever，MIT 许可）。核心组件包括：以本地文件加 git 哈希链存储的记忆体（支持备份到私有仓库）、面向新手的四句话教程、按系统选择 bootstrap.ps1/bootstrap.sh 的一键安装流程，以及内置技能库与工程书货架。默认本机模式，出网仅限模型 API 请求与用户主动配置的备份。提供远程 MCP 只读接入与 WebMCP 调用。在 DeepSeek Harness 0.2.2-rc.1 上验证，官方标注为 Developer Preview 可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆体以本地文件存储，每笔记忆对应一次 git 提交并构成哈希链
- 按系统分发 bootstrap.ps1（Windows）与 bootstrap.sh（macOS/Linux）一键安装
- 提供远程 MCP 服务器（5 个只读工具）与 mcpServers 格式配置
- 通过 Gitee/GitCode/腾讯 CNB 三处国内镜像与 GitHub 自动同步

## 适用场景

- 新电脑上一句话完成 DeepSeek Harness 环境安装与配置
- 跨窗口/跨设备保留 AI 协作进度与个人偏好记忆
- 为 Agent 客户端接入 MCP 查询安装指引与技能市场

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: iLang 开发、面向 DeepSeek Harness 用户的开源工具包，提供本地记忆、新手教程、一键安装和技能库。
> L43: **新手教程** · 第一句，先学 iLang。教程不教你用 DSH：第一句让它去读 iLang 运行文件，读完用三句话告诉你学到了什么；第二句让它把你跑起来；第三句配模型，新手默认 deepseek-flash；第四句把灵魂写进

## 星数曲线

```mermaid
xychart-beta
    title "adsorgcn/DeepSeekHarness 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-24"]
    y-axis "stars" 18 --> 26
    line [19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-25 19 → 2026-12-24 25（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `575b13943983` · [字段定义](../../DATASET.md)*
