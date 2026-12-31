# kellyvv/BotBod

⭐ 13 · C · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kellyvv/BotBod) · [官网](https://kellyvv.github.io/BotBod/) · 个人维护 · 中文 README

**开源个人 AI 硬件身体：一块开放外壳，接入任意 AI agent**

ESP32-S3 屏幕硬件+固件项目，为个人 AI agent 提供桌面实体载体：通过 Web Serial 在 Chrome 中一键刷入固件，配备角色画廊、60 FPS Wi-Fi 换装系统与 AI 换装工作室，支持触摸/语音/翻转手势等 16 种情绪反应，硬件端集成物理确认按键用于敏感操作审批。AI 大脑与硬件解耦，通过适配器接入 Grok、OpenAI、Coze、n8n/Dify webhook 或本地 agent，可自托管 Hub，需自购约 $35 的现成开发板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chrome Web Serial 一键刷入，无需焊接
- 60 FPS 全身换装：Wi-Fi 热切换 BBDV01 包，AI Studio 依描述自动生成 8 段动画
- MCP 工具（botbod_set_wardrobe / botbod_create_custom_outfit）供任意 agent 调用
- 物理按键审批机制，敏感操作需人工确认

## 适用场景

- 给我的个人 AI 一个桌面实体形象，替代手机聊天窗口
- 多款现成开发板间自由刷机换角色，不绑单一厂商云
- 让 AI 执行敏感操作前按实体按键人工确认

## 场景标签

 · 领域:AI 硬件/桌面 AI 伴侣

## 证据(README 行号)

> L56: Closed \$299 AI gadgets lock your screen, memories, and cloud into one vendor. BotBod keeps the **AI brain**, your 
> L96: - [x] Open device, wearable, adapter & physical-tool standards (`BBP-Lite/1.0`, `BBP-BLE/1.0`, `Adapter-ABI/1.0`, `
> L14: **BotBod gives any personal AI a real desk body: one open shell, any AI brain, on a ~\$35 off-the-shelf screen.**

## 星数曲线

```mermaid
xychart-beta
    title "kellyvv/BotBod 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 14
    line [5, 8, 10, 12, 13, 13]
```

2026-12-12 5 → 2026-12-31 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0365fb064a3c` · [字段定义](../../DATASET.md)*
