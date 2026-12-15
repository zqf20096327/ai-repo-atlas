# thesnarkitecht/rembrandt

⭐ 227 · C++ · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/thesnarkitecht/rembrandt) · 个人维护

**面向摄影者的免费本地照片编辑器：RAW、蒙版与端侧 AI**

为 macOS/Windows/Linux 提供的免费照片编辑器，定位无账号、无订阅、无追踪，支持 RAW 解码、蒙版、HDR、图库管理，并可在浏览器中自托管使用。AI 功能在设备端运行：文字/语音指令编辑（Needle 3 本地模型）、AI 主体/深度蒙版、AI 降噪、Super Resolution、生成式移除、CLIP 智能搜索，且可在设置中整体关闭 AI。编辑以 XMP sidecar 保存，原图不被修改；README 注明编辑引擎仍在迭代，版本更新后同一编辑效果可能有差异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 端侧 AI：本地语言模型 Needle 3（36 MB）解析文字/语音编辑指令
- Super Resolution 2×/4×、AI Denoise、Refocus 运行于 GPU/Core ML
- 1,000+ 相机 RAW 解码，编辑保存为标准 XMP sidecar
- 提供桌面安装包与自托管 server 模式（无依赖单二进制）

## 适用场景

- 在本机离线编辑 RAW 照片并管理图库
- 把照片库所在电脑开成服务，在浏览器里编辑
- 用自然语言指令调整影调和色彩
- 导入 Lightroom 预设和 Lightroom Classic 目录继续工作

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  A free photo editor for macOS, Windows and Linux.
> L79:  Needle 3, a 36 MB language model that runs on your
> L151: - **On-device AI**: Refocus, background replacement. Nothing is uploaded.

## 星数曲线

```mermaid
xychart-beta
    title "thesnarkitecht/rembrandt 星数(近 17 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 208 --> 228
    line [209, 210, 211, 212, 214, 216, 217, 218, 219, 220, 221, 223, 224, 227, 226, 227, 227]
```

2026-11-16 209 → 2026-12-15 227（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `a3d86faa5798` · [字段定义](../../DATASET.md)*
