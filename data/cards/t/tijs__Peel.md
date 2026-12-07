# tijs/Peel

⭐ 10 · Swift · NOASSERTION · 推送 2026-06-28 · [GitHub](https://github.com/tijs/Peel) · 个人维护

**macOS 原生本地抠图应用：拖入图片生成透明 PNG**

Peel 是一款原生 macOS 应用，用于移除图片背景：拖入或粘贴图片，保存透明 PNG。核心机制是通过 CoreML 在设备端运行 RMBG-2.0 分割模型（可用 Apple 神经引擎），模型从 Hugging Face 下载并缓存到本地（标准版约 233 MB，高质量版约 461 MB），首次下载后可离线使用。支持 PNG、JPEG、HEIC、WebP 等多种输入格式，图片不上传服务器。要求 macOS 14 及以上，Apple Silicon 或 Intel 芯片。应用代码 MIT 许可，模型为 CC BY-NC 4.0 仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 CoreML 在设备端运行 RMBG-2.0 模型，可使用 Apple 神经引擎
- 拖拽/粘贴输入，输出透明 PNG，首次下载模型后离线可用
- 支持 PNG、JPEG、HEIC、WebP、TIFF、BMP、GIF 输入格式
- 通过 Homebrew cask 或签名公证的 dmg 安装

## 适用场景

- 在 Mac 上本地批量处理证件照或商品图的背景移除
- 需要图片不出本机的隐私场景下抠图
- 为设计工作流快速生成透明底素材

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: A native macOS app for removing image backgrounds on your Mac. Drag in an
> L43: Peel runs the RMBG-2.0 segmentation model through CoreML, using the Apple

## 星数曲线

```mermaid
xychart-beta
    title "tijs/Peel 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-07 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `50a336c6d22a` · [字段定义](../../DATASET.md)*
