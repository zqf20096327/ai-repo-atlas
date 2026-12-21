# INotSleep/ripcord

⭐ 3 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/INotSleep/ripcord) · 个人维护

**非官方 Windows 客户端：语音/文字驱动 AI 操控真实鼠标键盘**

用 Rust 编写的单文件 Windows 客户端，对接 ChatGPT 桌面版 Skydive（computer use）功能背后的未公开接口。屏幕经 GDI 捕获后以 H.264 视频、麦克风以 Opus 音频经 WebRTC 上行，模型返回的 computer.* 命令经 SendInput 执行。默认 Dry run 启动，需手动切 Live，支持 Ctrl+Alt+End 紧急停止、风险步骤 Allow/Deny 确认、会话日志本地保存。要求已开通 Skydive 的 ChatGPT 账号并本机登录 Codex。依赖未公开接口，接口变更即失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕以低延迟 H.264 视频经 WebRTC 流式上行，命令经 SendInput 执行
- 语音（Ctrl+Alt+M）或文字（Ctrl+Alt+Space）输入，会话内连续请求
- 默认 Dry run、每次启动需手动切 Live、Ctrl+Alt+End 紧急停止
- 支持游戏中相对原始鼠标移动与按住拖拽

## 适用场景

- 在 Windows 上用语音让模型代为操作桌面应用
- 让模型打开记事本输入文字等日常任务（Dry run 预览后切 Live）
- 用 ripcord check 只读检测账号是否开通 Skydive

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Independent Windows client for AI-assisted desktop control.**
> L40: - **Live computer use**: the screen is streamed to the model as low-latency H.264 video over WebRTC; the model
> L63: - A ChatGPT account for which OpenAI has enabled its Skydive feature (computer use in the ChatGPT desktop

## 星数曲线

```mermaid
xychart-beta
    title "INotSleep/ripcord 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6bac82e0eefe` · [字段定义](../../DATASET.md)*
