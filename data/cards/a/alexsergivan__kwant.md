# alexsergivan/kwant

⭐ 751 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队二进制：多账号空间、审批与例程**

以单个二进制形式自托管运行的 AI 机器人团队应用：主 bot 将任务分派给其他 bot，并需通过检查才标记为 Verified；风险步骤进入 Needs you 审批队列（含支付类强制审批），Dev 模式在推送前检查密钥、虚构依赖包与被削弱的测试，并由第二个 bot 复审。支持例程定时任务、口袋应用、多空间隔离各自的 AI 账号，账号耗尽时按序切换到下一个。提供桌面应用（macOS/Linux/Windows beta）、服务器安装脚本、Docker Compose 与 Helm chart；首次启动从 PyPI 与 Hugging Face 下载 Laya 路由器及模型，可用 --no-laya 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主 bot 分派任务，完成需经检查并保留证据回执
- Needs you 审批队列，支付步骤强制询问，手机端可答复
- 多空间多账号管理：Claude/Codex/Grok 登录、API key 或自有模型服务器
- 浏览器操作、MCP 工具、记忆与技能、网页事实精确引用

## 适用场景

- 在一台笔记本或服务器上运行属于自己的 bot 团队处理日常任务
- 让 bot 自动执行改动代码的工作，关键命令与部署需人工批准
- 用已有的 Claude/ChatGPT/Grok 账号按优先级轮换使用
- 设置每日例程（如晨间错误检查）并生成访客可扫码加入的小应用

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L58: **Your spaces, your accounts.** Keep work and home apart, each with its own bots. Use the Claude, Codex or Grok log

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 694 --> 756
    line [700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741, 742, 744, 745, 746, 748, 750, 751]
```

2026-12-02 700 → 2027-01-01 751（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `ec1e695aeec4` · [字段定义](../../DATASET.md)*
