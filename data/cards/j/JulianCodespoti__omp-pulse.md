# JulianCodespoti/omp-pulse

⭐ 21 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/JulianCodespoti/omp-pulse) · [官网](https://juliancodespoti.github.io/omp-pulse/) · 个人维护

**omp AI 编程 agent 的手机端与 PWA 远程伴侣应用**

面向 omp（Oh My Pi）编程 agent 的移动伴侣应用，提供 Android 原生应用与 PWA 两种形态：桌面模式下，与本机 omp 共存的小程序通过 Tailscale 提供私有 HTTPS 地址，手机可实时查看 agent 的文件读写与测试运行、单点回答其提问、在终端中执行命令并审查变更；手机模式在 Android（64 位、7.0+、约 600 MB 空间）上直接运行 omp，无需电脑。无中间账号与服务器，凭据留在本地设备；手机模式基于 proot 且非安全沙箱；无 iOS 原生应用。MIT 许可，独立于 omp 官方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时展示 agent 的文件读取、代码修改与测试运行，可中途介入或停止
- 通过捆绑扩展链接任意终端中的活动 omp 会话，会话写入权仲裁防止双写
- 本地语音转文字（在用户自己的电脑上处理），可中途切换模型
- 支持插件扩展界面元素，需用户批准后运行

## 适用场景

- 离开工位时跟进长时间运行的编程任务并回答 agent 提问
- 在无电脑条件下用 Android 手机直接运行 omp 完成编码
- 在手机上审查 agent 即将落盘的代码改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Your AI coding agent, in your pocket. Follow, answer and steer omp (Oh My Pi) from Android or iPhone, or run it nat
> L46: The same app either way. There is no Pulse account and no Pulse server in the middle: your code stays on your hardw
> L102: Pulse is one small program that runs next to omp on your computer, plus the app on your phone. The program keeps y

## 星数曲线

```mermaid
xychart-beta
    title "JulianCodespoti/omp-pulse 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 22
    line [10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-27 10 → 2026-12-26 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9532a789ddfa` · [字段定义](../../DATASET.md)*
