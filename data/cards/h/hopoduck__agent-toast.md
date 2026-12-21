# hopoduck/agent-toast

⭐ 26 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/hopoduck/agent-toast) · [官网](https://github.com/hopoduck/agent-toast/releases/latest) · 个人维护

**给 Claude Code/Codex CLI 用户的桌面通知工具：agent 需要时弹窗并一键回到终端**

基于 Rust + Tauri + Vue 的 Windows 桌面通知应用，通过注册 Claude Code（15 种）与 Codex CLI 的 hook 事件，在任务完成、权限请求、输入等待、会话启停等 18 类事件发生时弹出自定义 toast；点击通知可激活发起通知的终端窗口，终端获得焦点后通知自动消失，已在焦点时则跳过。支持远程 Linux 服务器经 HTTP 接收通知、多显示器四角定位、通知声音、统计面板与韩/英 UI。从 Releases 下载或以 Node.js 18+/pnpm/Rust 自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 种 hook 事件覆盖 Claude Code 与 Codex CLI，设置页自动注册
- 点击通知激活原终端窗口，回焦自动消隐、焦点内跳过
- 远程 Linux 服务器 agent 通知经 HTTP 推送到桌面 toast
- 桌面宠物联动、通知统计、实时样式预览与韩/英双语 UI

## 适用场景

- 长任务跑在 Claude Code 里时不用守着终端等提示
- 远程 Linux 服务器上的 agent 请求权限时桌面收到提醒
- Codex CLI 会话结束后通过通知点击直接回到对应终端

## 场景标签

 · 领域:开发者工具/桌面通知

## 证据(README 行号)

> L19: - **클릭 한 번**으로 알림을 띄운 그 터미널 창을 바로 활성화
> L22: - 작업 완료·권한 요청·입력 대기·세션 시작/종료 등 **18가지 훅 이벤트** (Claude Code 15가지, Codex 전용 포함)
> L130: ## 🤔 왜 커스텀 알림 창인가요?

## 星数曲线

```mermaid
xychart-beta
    title "hopoduck/agent-toast 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-22 26 → 2026-12-21 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3107535f46b4` · [字段定义](../../DATASET.md)*
