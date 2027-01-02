# alexsergivan/kwant

⭐ 751 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI bot 团队：多账号、审批与例行任务**

以单个 Rust 二进制加 React 界面交付的自托管多 bot 系统：主 bot 将任务分派给其他 bot，第二 bot 复核结果，风险步骤需用户批准，任务经检查通过才标记 Verified。支持空间隔离工作与个人账号，接入 Claude/Codex/Grok 登录或 API key 并自动切换；提供例行任务、二维码 Pocket 应用、手机 Home Screen 访问与 Helm/Kubernetes 部署。安装方式含安装脚本、桌面应用与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主 bot 分派任务并复核，任务需通过检查才标记 Verified 并留存证据
- Dev mode 检查密钥、编造依赖包与被削弱的测试，支付等风险步骤必须审批
- 支持 Claude/Codex/Grok 账号与 API key，用量耗尽自动切换下一账号
- 安装脚本、桌面应用（macOS/Linux/Windows beta）、Docker 与 Helm chart 多种部署形式

## 适用场景

- 在一台笔记本或服务器上运行自己的 AI bot 团队处理日常任务
- 要求 bot 执行命令和部署前逐条人工审批
- 将工作与个人账号分空间隔离，并复用已付费的 AI 订阅
- 通过手机浏览器在 Home Screen 上审批与查看待办

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L38: **A team, and “done” means checked.** The lead bot hands the job to the bot that fits and checks the answer. A task
> L63: **Private by default.** kwant sends nothing to us, and its interface loads nothing from other servers. Your message

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 694 --> 756
    line [699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741, 742, 744, 745, 746, 748, 750, 751, 751]
```

2026-12-03 699 → 2027-01-02 751（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `cabb67222ea5` · [字段定义](../../DATASET.md)*
