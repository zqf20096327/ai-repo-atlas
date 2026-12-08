# Goldloli/image-studio

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Goldloli/image-studio) · [官网](https://github.com/Goldloli/image-studio/releases/latest) · 个人维护 · 中文 README

**本地优先桌面图片工作台：文生图/编辑/去背景/4×放大**

基于 Rust、Tauri 2 与 React 的桌面应用，面向 Apple Silicon macOS 与 Windows x64。内置七个固定版本的本地模型（Z-Image Turbo、FLUX.2 Klein 4B、Qwen-Image 2.1 等），提供文生图、单图编辑、去背景与精确 4× 放大共八项能力；模型执行、对话与作品均保留在本机，不使用云端图像 API 或云存储。按设备显存自动选择 standard（≥12 GB VRAM）或 compact（≥8 GB VRAM）执行档位；模型权重与 Python 运行时不打包，每个生成模型需下载 25–33 GB。发布物为 Windows NSIS 安装包与 macOS DMG，未签名，需自行校验 SHA-256。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个固定版本本地模型、八项图像能力（生成/编辑/去背景/4×放大）
- 按设备显存自动选择 standard/compact 两档执行并自动降级
- 本地执行：无托管图像 API、无云项目存储，SQLite 本地作品库
- 固定模型版本、逐文件 SHA-256 与固定运行时保证身份确定性

## 适用场景

- 在本地 GPU 上文生图与图像编辑而不上传数据
- 批量去背景并导出透明 RGBA 图
- 对已有图片做精确 4 倍放大
- 以对话工作台管理提示词、草稿与生成作品

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: Image Studio is a local-first desktop image creation studio for Apple Silicon
> L97: - **Seven certified models / eight capabilities** on both macOS and Windows.
> L101: - **Local execution**: no hosted image API or cloud project storage.

## 星数曲线

```mermaid
xychart-beta
    title "Goldloli/image-studio 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `32d5da92b2c5` · [字段定义](../../DATASET.md)*
