# yanfei0725/dsh-qwen-paint

⭐ 53 · JavaScript · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/yanfei0725/dsh-qwen-paint) · [官网](https://yanfei0725.github.io/dsh-qwen-paint/) · 个人维护 · 中文 README

**DSH 助手插件：经本机 ComfyUI 生图/视频/TTS，无需 API 密钥**

面向 DSH（DeepSeek Harness）助手的本机媒体生成插件：在对话中通过 draw_image / generate_video / generate_speech / generate_hybrid 等工具产出图像、视频与语音，底层经本机 ComfyUI 调用 Qwen-Image、Wan 2.2 / XT-5B、Qwen3-TTS 等模型。数据仅走 127.0.0.1 回环并由代码层围栏强制，无需 API 密钥。支持局部重绘、扩图、放大、1–16 张参考图编辑、生成历史 SQLite 检索、CPU 指令集五档加速。0.33.0 起许可为 BSL 1.1，0.32.1 及更早仍 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文生图/图生视频/TTS/图→音→视频混合生成，经本机 ComfyUI 完成
- 出图数据仅走本机回环，代码层强制围栏，无需 API 密钥
- AVX2/AVX512 指令集自动识别，五档 CPU 加速（含 --cpu 强制纯 CPU）
- 圈选重绘、四向扩图、元素移除等图片编辑与 SQLite 生成历史检索

## 适用场景

- 在 DSH 对话里说一句需求就出图或出视频
- 对生成结果圈选重绘、擦除路人、外扩画幅
- 给图片配一段克隆音色的旁白合成短片
- 翻历史记录找回上周生成的图继续编辑

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: |文生图|`draw_image`|按提示词出图，成品落盘并直接显示在会话里|
> L16: |文生视频 / 图生视频|`generate_video`|经本机 ComfyUI 调用 Wan 2.2 / XT-5B 系列视频模型，成品落盘并显示在会话里；支持首帧 I2V（`startImage`）与尾帧参考（`endIma
> L23: - **本地、免 API**：出图数据（提示词与图片）只发往本机 `127.0.0.1` / `localhost` / `::1` 的 ComfyUI，由 `lib/net-guard.js` 在代码层强制；**无需任何 API

## 星数曲线

```mermaid
xychart-beta
    title "yanfei0725/dsh-qwen-paint 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-14", "2026-12-18"]
    y-axis "stars" 43 --> 54
    line [44, 45, 46, 48, 49, 51, 52, 53, 53]
```

2026-11-19 44 → 2026-12-18 53（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c3497f8efac2` · [字段定义](../../DATASET.md)*
