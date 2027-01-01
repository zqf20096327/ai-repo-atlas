# mmlong818/voxpilot

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mmlong818/voxpilot) · 个人维护 · 中文 README

**Windows/macOS 开源语音桌面代理：说话即操作屏幕**

基于 MIT 开源项目 freefall 二次开发的桌面语音控制代理：点击悬浮麦克风按钮后语音下达指令，系统读取屏幕截图、打开本地应用、执行点击/拖拽/滚动等多步操作，并通过前后截图对比验证执行结果；用户触碰鼠标或键盘立即收回控制权。采用双层语音架构：实时语音执行单步操作，多步工作流委派给 OpenAI Responses API 原生 computer 工具。内置本地记忆系统（已安装应用索引、用户习惯与演示例程）、密码字段遮蔽、红框高危确认与零遥测策略。提供约 23MB 的 Windows 一体安装包，端用户无需 Python/终端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双层语音架构：实时语音执行单步操作，多步任务委派给 OpenAI 原生 computer 工具
- 任务执行中可语音追加修正（Steer），基于最新截图自适应
- 前后截图对比的执行结果验证循环，自动区分单击/双击目标
- 强制安全机制：密码遮蔽、高危红框确认、Esc×2 紧急停止、User Always Wins 手动接管

## 适用场景

- 语音让电脑自动打开应用、播放歌曲、完成多步桌面操作
- 任务执行中随时插话修正需求，无需中断重来
- 录制 Watch-Me-Do 演示后将其保存为本地例程一键重放
- 远程通过手机浏览器配对控制局域网内电脑

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Click the floating microphone orb and speak naturally — VoxPilot sees your screen, opens local apps, clicks, double-
> L42:  - **Two-Layer Voice Architecture**: Full-duplex realtime voice (`gpt-live-1.2` / `gpt-realtime-2.1` over WebSocket
> L16: > **VoxPilot has ONLY been tested end-to-end with official OpenAI GPT models** (`gpt-6.1-terra`, `gpt-live-1.2`, an

## 星数曲线

```mermaid
xychart-beta
    title "mmlong818/voxpilot 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ee72c5a8d912` · [字段定义](../../DATASET.md)*
