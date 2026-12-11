# Anantha-Gokula-Raman-J/Reelsmith

⭐ 3 · Dart · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Anantha-Gokula-Raman-J/Reelsmith) · [官网](https://github.com/Anantha-Gokula-Raman-J/Reelsmith/releases/latest) · 个人维护

**Windows/Android 上的无损视频压缩转换工具，可用自然语言对话编辑**

开源视频工具箱：压缩（Visually lossless 等质量预设）、格式转换、裁剪、GIF/快照/音频提取、内置播放器与队列。AI 部分为编辑器中的对话式剪辑：模型只能调用 17 个经校验的 JSON 工具，改动需人工 Accept/Reject 确认；默认离线内置规划器，联网模式为自带 key。FFmpeg 打包在发布包内，全程本地处理不上传。提供 Windows ZIP 与 Android APK，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式剪辑：LLM 经 17 个校验工具操作编辑器，改动需 Accept/Reject
- 默认设备端离线规划器，无 key 无网络也可完成常见剪辑请求
- 无损压缩/转换/裁剪/GIF/音频提取，输出不覆盖原始文件
- Windows 打包 FFmpeg（NVENC/Quick Sync/AMF + CPU 回退），Android 用 Media3/MediaCodec

## 适用场景

- 把手机视频压缩变小且画质无明显损失
- 转换成 TV/网站/聊天应用需要的格式
- 用一句自然语言完成裁剪、竖屏化、变速等常见剪辑
- 从视频导出 GIF、截帧或音频

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: Reelsmith is a free, open-source video toolkit for **Windows** and **Android**. It shrinks videos without visible q
> L41: - **LLM tool calling, done safely.** One provider-neutral transport speaks the OpenAI chat-completions format and A
> L104: - **On-device only** (the default): no key, no network. A built-in planner understands the common requests above a

## 星数曲线

```mermaid
xychart-beta
    title "Anantha-Gokula-Raman-J/Reelsmith 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `20da2fa3791a` · [字段定义](../../DATASET.md)*
