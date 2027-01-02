# yStaruck/orkazen

⭐ 3 · 推送 2026-12-31 · [GitHub](https://github.com/yStaruck/orkazen) · 个人维护

**Windows 桌面端：一个会话里编排多个 AI 编码代理协作与互审**

Orkazen 是一款 Windows 桌面应用（Tauri/Rust），把 Claude Code、Codex、ACP 协议代理及本地模型组成一个团队，在单一对话中分工执行任务：一个代理提出修改、另一个审查、用户逐行查看 diff 后批准，改动先写入 Git 副本再提交或开 PR。内置 Vigia 监视器（不耗 token 地监测网站/日志/测试变化）、本地语义搜索、语音对话与转写、多账户配额管理与操作导出。使用前提：未签名安装包、Git 副本非沙箱、外部代理会将数据发送给其提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多代理流水线：提议—审查—用户批准后才落盘，改动基于 Git 副本
- Vigia 监视器不用 AI 即可监测站点/日志/测试变化
- 支持本地模型离线运行，无需订阅；并支持 ACP 协议代理（Gemini CLI、OpenCode、Goose）
- MCP 只读接入：外部 Claude Code/Codex 可查询团队

## 适用场景

- 让多个 AI 代理互相审查代码变更后再合并
- 不订阅付费模型，用本地模型离线跑代理任务
- 监视网站或日志变化并自动生成应对草案
- 从一个自然语言请求生成小型完整应用并逐步修复

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: Eles constroem, conferem o trabalho um do outro e vigiam o que importa. Você manda.
> L96: |Claude Code e Codex|leem, constroem no projeto e trabalham em cópias separadas|

## 星数曲线

```mermaid
xychart-beta
    title "yStaruck/orkazen 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `51b4fac576ea` · [字段定义](../../DATASET.md)*
