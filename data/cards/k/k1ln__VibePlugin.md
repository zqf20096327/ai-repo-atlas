# k1ln/VibePlugin

⭐ 13 · HTML · MIT · 推送 2026-12-30 · [GitHub](https://github.com/k1ln/VibePlugin) · [官网](https://k1ln.github.io/VibePlugin/) · 个人维护

**让音乐人用一句话提示词生成可用 VST3 插件的工具**

VibePlugin 提供两个 VST3 插件（效果器 FX 与合成器 Synth），本身不含固定音色：用户输入文字描述，由外部 AI（Claude）现场生成 AssemblyScript 编写的 DSP 代码与 HTML 界面，编译为 WASM 后在插件内运行。生成的插件可保存为 .vstai 文件、分享或导出为独立插件，生成完成后完全离线运行。插件本身免费开源（AGPL-3.0），但生成需接入三种 AI 通道之一：自备 Anthropic API key、浏览器复制粘贴 Claude（免费）、或付费的 VibePlugin Cloud 点数。提供 macOS/Windows/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 由 Claude 运行时生成 AssemblyScript DSP 与 HTML 界面，编译为 WASM 运行
- 生成结果保存为 .vstai 文件，可分享或导出为锁定版独立插件
- 三种 AI 接入通道：自有 API key / 浏览器复制粘贴（免费）/ Cloud 点数
- 生成后完全离线运行，无需任何工具链或许可密钥

## 适用场景

- 在 DAW 里用一句话生成想要的效果器或合成器
- 把生成的插件保存分享给其他人使用
- 对话式迭代调整已生成插件的音色与界面

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: VibePlugin is two VST3 plugins for your DAW — an effect (**VibePlugin FX**) and a
> L27: > **Read this first:** VibePlugin doesn’t contain an AI — it writes plugins by
> L141: This is the one piece of setup VibePlugin can’t do for you. The plugin is the

## 星数曲线

```mermaid
xychart-beta
    title "k1ln/VibePlugin 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-14 10 → 2026-12-31 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `88199c211752` · [字段定义](../../DATASET.md)*
