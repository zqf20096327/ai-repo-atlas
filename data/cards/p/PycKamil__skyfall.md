# PycKamil/skyfall

⭐ 3,439 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PycKamil/skyfall) · [官网](https://skyfallmac.github.io/) · 个人维护

**本地运行的 macOS 屏幕理解操作 agent，数据不出本机**

面向 macOS（Apple silicon、macOS 27+）的本地优先 computer-use agent：驻留菜单栏，用户语音或文字下达请求，应用读取屏幕、经 LiteRT-LM 在 Apple Neural Engine 上用 Gemma 4 E2B 微调模型规划下一步操作，执行前逐应用请求授权，不可逆操作始终二次确认。设计上拒绝任何托管模型 API 与非 loopback 推理端点，屏幕帧、提示词与日志均留在本机。语音输入用 Parakeet TDT + Silero VAD 或 Apple SpeechAnalyzer（可选）。当前为 alpha，模型下载约 3.2 GB，依赖 nightly 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 规划与屏幕理解经 LiteRT-LM 在 Apple Neural Engine 上本地推理
- 决策级联：即时规则层、模型路由、元素选择与截图查看分层执行
- 逐应用授权机制（Allow Once / Always Allow / Just Show Me）与全局停止快捷键
- 可选本地语音输入（Parakeet TDT + Silero VAD）与模型管理（下载/暂停/校验）

## 适用场景

- 用语音或文字让 agent 代为操作 Mac 应用
- 屏幕数据不能离开本机的自动化场景
- 通过 CLI 预览模式检查任务执行计划

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local-first computer-use agent for macOS.
> L41: run on the Apple Neural Engine through LiteRT-LM and Gemma 4 E2B; vision
> L52:  reject hosted inference.

## 星数曲线

```mermaid
xychart-beta
    title "PycKamil/skyfall 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3106 --> 3469
    line [3136, 3323, 3400, 3439, 3439]
```

2026-12-28 3,136 → 2027-01-02 3,439（+303）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `00153099d3aa` · [字段定义](../../DATASET.md)*
