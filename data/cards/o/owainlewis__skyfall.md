# owainlewis/skyfall

⭐ 4 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/owainlewis/skyfall) · 个人维护

**macOS 语音控制工具：本地命令加可选 Codex 屏幕操作**

用 Swift 编写的 macOS 菜单栏应用，用户通过语音或文本下发命令控制 Mac：启动应用、滚动、切换标签、输入文本等由系统原生控件执行，语音识别使用 macOS 内置英文识别且音频不出设备。视觉请求（查找并点击控件）走 Codex CLI 的 gpt-6.1-terra 远程推理，需用户批准共享窗口截图，每次操作需确认且上限四次。屏幕规划器为可选，无需 Codex 账户或 API key 即可使用本地命令。要求 macOS 14+，提供源码构建与 nightly 下载两种安装方式。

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

- 本地命令路由，基准测试 p95 0.0235 ms（文本提交到执行器入口）
- 语音识别在设备端完成，音频不离开 Mac
- 视觉请求逐操作审批，上限四次动作，二次本地捕获验证目标
- 无第三方 Swift 包依赖，MIT 许可

## 适用场景

- 用语音打开应用、滚动页面、切换标签
- 向 Codex 分享窗口截图以定位并点击界面控件
- 不便使用鼠标键盘时通过快捷键加语音操作 Mac

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Skyfall is an independent, open-source alternative to OpenAI Skydive for macOS 14 and later. The menu bar app is wr
> L18: |Launch apps, scroll, switch tabs or type|Native Mac controls|No model request|
> L21: The screen planner is optional. Try your first command without a Codex account, an API key or a separate model down

## 星数曲线

```mermaid
xychart-beta
    title "owainlewis/skyfall 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `146fda847c66` · [字段定义](../../DATASET.md)*
