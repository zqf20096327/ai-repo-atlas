# FangKuaiAAA/DSDiveX

⭐ 80 · JavaScript · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/FangKuaiAAA/DSDiveX) · 个人维护 · 中文 README

**语音驱动的 macOS GUI 电脑操作 Agent，说话即操作**

面向 macOS（Apple Silicon）的桌面自动化 Agent：用户通过语音（或键入）下达指令，程序以固定提示词结构 + 前后对比截图（每轮最多 2 张）驱动关闭思考模式的 DeepSeek 调用，流式输出极简工具 DSL 并逐行执行，经 Swift 原生 helper 调用 ScreenCaptureKit、CGEvent 与 AX 控件树操作真实桌面。语音侧为全本地链路：Silero VAD 切句 + Qwen3-ASR-0.6B（MLX）识别，配 180 条热词。作者声明项目仅迭代到第四版、部分功能未完善，暂不适配 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每轮固定结构提示词 + 前缀缓存（README 称命中率约 41%）压低往返延迟
- 关闭思考模式 + max_tokens=192 + 流式逐行执行的工具 DSL
- 全本地语音链路：Silero VAD + Qwen3-ASR-0.6B（MLX），含热词机制
- AX 控件树直操（press/set/focus）、窗口管理与聚焦搜索集成

## 适用场景

- 动口不动手地让 AI 帮我打开网页、找文件、操作桌面
- 离线环境下用本地语音识别给电脑下指令
- 本地部署 DeepSeek API Key 驱动的电脑自动化

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L17:  *这是一个GUI语音电脑操作AIAgent：\
> L129: - **全本地**：Silero VAD 切句 + **Qwen3-ASR-0.6B（MLX）** 识别，不上传音频、离线可用。
> L165:  Swift helper（抓屏 / CGEvent 鼠标键盘 / AX 控件 / 窗口 / 聚焦） ──> 真实桌面

## 星数曲线

```mermaid
xychart-beta
    title "FangKuaiAAA/DSDiveX 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 20 --> 85
    line [25, 39, 41, 46, 50, 55, 61, 80]
```

2026-12-21 25 → 2026-12-30 80（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `62d9542bfd08` · [字段定义](../../DATASET.md)*
