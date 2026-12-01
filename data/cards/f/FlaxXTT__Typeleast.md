# FlaxXTT/Typeleast

⭐ 124 · Swift · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/FlaxXTT/Typeleast) · [官网](https://typeleast.promptking.workers.dev) · 个人维护 · 中文 README

**给 Mac/Win 用户的按键听写工具：本地语音识别+AI 整理入光标**

TypeLeast 是一款免费开源的听写桌面应用，自称 Typeless 的平替：按 Fn 说话再按一次，语音经本地 SenseVoice（sherpa-onnx）识别，可用自带 API Key 的大模型整理成通顺文字写入光标处，支持全局翻译与 Skill/MCP 管理（Harness EQ 转盘）。本地识别配合本机 Ollama 可完全免费，无注册订阅。提供 macOS（Apple 芯片，14+）与 Windows 11 安装包，GPL-3.0 许可，可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按一下 Fn 完成听写，整理后文字直接写入光标处
- 本地语音识别（SenseVoice）配合本机 Ollama 可零 API 费用
- Fn+Shift 选中文本全局翻译
- Harness EQ 支持导入 Skill 或 MCP 归档调用

## 适用场景

- 长段口述整理成分点文字，免去打字
- 中英文语音输入与选中翻译
- 不想订阅付费听写服务的 Mac/Win 用户

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7:  按一下 Fn，说完再按一下。整理好的文字直接写到光标处。
> L19:  TypeLeast 技术架构。Swift 客户端录音并选择本地 MLX 或云端豆包识别，Node.js 按需整理转写文字，最后由 Swift 粘贴到光标处。图中也列出了翻译和 Harness EQ 的两个快捷入口。

## 星数曲线

```mermaid
xychart-beta
    title "FlaxXTT/Typeleast 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-25", "2026-12-01"]
    y-axis "stars" 9 --> 134
    line [20, 19, 32, 33, 45, 52, 66, 121, 122, 123, 124, 124]
```

2026-10-27 20 → 2026-12-01 124（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `42d60877e6af` · [字段定义](../../DATASET.md)*
