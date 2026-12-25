# luizsdev/mindsurf

⭐ 23 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/luizsdev/mindsurf) · 个人维护

**macOS 开源语音桌面代理：本地路由加云 AI 控制电脑**

Swift 编写的原生 macOS 语音与桌面控制代理：语音识别（内置 Earlybird，可选 Parakeet v2）在设备端完成，本地路由约 100 ms，简单指令由本地 Qwen3-VL-4B 在 Metal llama-server 上处理，复杂任务升级到 Claude/Gemini/GPT/OpenRouter 云模型。点击前通过 clickProof 复核 Accessibility 元素，所有动作经 SafetyGate 检查；Privacy Shield 在截图离开本机前遮蔽敏感信息。要求 Apple Silicon 与 macOS 14+，提供 DMG 安装包与源码构建，MIT 许可。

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

- 本地确定性指令约 0.4 s，本地路由 Qwen3-VL-4B 107 ms p50
- clickProof 点击前复核与 SafetyGate 安全检查
- 编号徽章叠加（最多 48 个）支持语音点选
- Privacy Shield 本地遮蔽密钥/密码字段后才上传截图

## 适用场景

- 用语音控制 macOS 打开应用、切换标签、排列窗口
- 低延迟本地路由处理日常指令，复杂任务交给云模型
- 隐私敏感场景下让截图数据先本地脱敏再处理

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L1: Mindsurf — Open-source macOS voice & desktop agent
> L12:  ~100 ms local routing, on-device speech recognition, pre-click verification, and numbered overlays.
> L13:  Built for both fast local models and cloud AI (Claude, OpenAI, Gemini, OpenRouter, or your ChatGPT plan).

## 星数曲线

```mermaid
xychart-beta
    title "luizsdev/mindsurf 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19 --> 24
    line [20, 21, 23, 23]
```

2026-12-21 20 → 2026-12-25 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `78cc9665c69d` · [字段定义](../../DATASET.md)*
