# wangjc683/galley

⭐ 75 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/wangjc683/galley) · 个人维护 · 中文 README

**本地运行的个人 AI 助理：替你在终端、文件与浏览器中完成任务**

基于 Tauri + Rust Core + Python runner 的桌面 AI 助理应用，内置 GenericAgent 衍生引擎，可直接操作终端、文件、键鼠、屏幕视觉与已登录的 Chrome/Edge 浏览器。长任务交由工作台子任务执行，完成后汇报；支持自建待办与提醒、用户备忘录、定时任务、WeChat/飞书/Telegram/Discord IM 通道。GUI 与 CLI 为对等前端，外部 agent（如 Claude Code）可经 galley CLI 以 Supervisor 身份接入同一会话。数据与记忆留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统级执行：终端、文件、键鼠、屏幕视觉、ADB 控制手机
- 浏览器扩展接入用户已登录的 Chrome/Edge，无需重复登录
- 子任务交接与回报机制，assistant 校验子任务结果
- galley CLI 供外部 agent（Claude Code/Codex）作为 Supervisor 接入

## 适用场景

- 让助理在本机代为订票、查订单、填表单
- 用自然语言把周期性工作设为定时任务
- 在微信/飞书等 IM 上与同一助理对话
- 让 Claude Code 通过 CLI 检查和驱动 Galley 会话

## 场景标签

`AI 助手` `GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Galley is a personal assistant that runs on your own computer.**
> L44: Powered by the bundled engine — a derivative work of GenericAgent, shipped inside the installer, ready on first lau
> L50: - 🔌 **Any model, including local ones** — sign in with ChatGPT to use your plan, or bring your own API key: presets

## 星数曲线

```mermaid
xychart-beta
    title "wangjc683/galley 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-22", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 72 --> 76
    line [73, 74, 73, 74, 73, 74, 75, 75]
```

2026-11-14 73 → 2026-12-13 75（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `22b0408afe3b` · [字段定义](../../DATASET.md)*
