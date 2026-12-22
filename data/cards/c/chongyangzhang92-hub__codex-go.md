# chongyangzhang92-hub/codex-go

⭐ 150 · Kotlin · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/chongyangzhang92-hub/codex-go) · [官网](https://solnext.app/) · 个人维护 · 中文 README

**让开发者在 Android 手机上运行 Codex CLI 与虚拟屏 GUI agent**

面向 Android 用户的移动端 agent 工具：内置 Codex CLI 在手机本地运行，配合 Skydive 类虚拟屏引擎在无 PC、无 root 条件下操控多个应用界面；集成 Dot/Muse 云电脑伴侣功能，可把异步任务委托给云端执行；APK 内打包完整可编译源码（codex-go-source）与设备端自编译脚本，agent 可在手机上修改并重建自身 APK。模型通过 BYOK 接入自选供应商，项目独立开发、与 OpenAI 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Codex CLI 与多虚拟屏在 Android 本地运行，无需 PC 与 root
- APK 内置完整可编译源码与设备端自建脚本（--bootstrap-sdk/--build-apk）
- Dot/Muse 云电脑伴侣：任务委托云端、定时主动提醒
- BYOK 接入 DeepSeek/OpenAI/Claude/Gemini/OpenRouter 或自定义端点

## 适用场景

- 在手机上并行操控多个购物/应用界面完成比价等任务
- 把长时间任务委托给云电脑，手机锁屏后继续执行
- 让 agent 在设备上修改并重新编译应用自身源码
- 通过圈搜/语音等方式对屏幕内容提问与检索

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L15: **Bring Codex to your phone — with an on-device Skydive-class virtual-screen engine (no PC, no root), Dot (full Cha
> L80: Codex CLI runs directly on your Android phone. Describe a task and codex go decides when to use the command line an
> L37:  • Bring Your Own Model (BYOK) : shown running on <code>deepseek-flash</code>, or switch in one tap to OpenAI, Clau

## 星数曲线

```mermaid
xychart-beta
    title "chongyangzhang92-hub/codex-go 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 135 --> 151
    line [136, 137, 141, 150]
```

2026-12-18 136 → 2026-12-22 150（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fbb47ebae0f8` · [字段定义](../../DATASET.md)*
