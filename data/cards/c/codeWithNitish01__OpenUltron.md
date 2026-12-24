# codeWithNitish01/OpenUltron

⭐ 3,462 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**Windows/Android 免费语音 AI 助手，可代为操作设备**

面向个人用户的语音助手，覆盖语音问答、提醒、日历/邮件、摄像头视觉、屏幕解读等功能，并提供 Pilot 模式：读取屏幕按钮与字段后自动点击、滚动和输入，在发帖/发送/购买/删除等操作前先询问确认。支持三种推理方式：链接的 PC、OpenRouter/NVIDIA/Google 免费 key、或手机本地的 Gemma；PC 端可用 Ollama 完全离线。Windows 端需 uv 与 Node.js 22+ 从源码安装，Android 提供 APK 测试版，尚无 Play Store 或 iOS 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Pilot 模式自动操作 Windows 应用与网页，风险操作前询问
- 唤醒词与语音识别离线运行，支持 Voice ID 只响应本人
- 本地 Ollama 或手机 Gemma 可完全离线使用
- PC 与手机通过 Tailscale QR 码配对，共享聊天历史

## 适用场景

- 动口不动手地查询天气、日程、邮件并设置提醒
- 让 AI 代为操作手机 App 或电脑网页完成发帖等动作
- 希望语音助手在断网/本地环境下仍可使用
- 用摄像头翻译菜单或识别物品

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### One free, open-source assistant for Windows and Android. Ask it anything out loud, or switch on **Pilot** and it
> L55: |**Pilot**: clicks or taps, scrolls and types in your apps|✅|✅ Android 11+|
> L63: |Works offline|✅ with Ollama|✅ with Google Gemma|

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 3807
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478, 1866, 2249, 2683, 3064, 3462]
```

2026-12-02 4 → 2026-12-24 3,462（+3,458）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bf6b26415849` · [字段定义](../../DATASET.md)*
