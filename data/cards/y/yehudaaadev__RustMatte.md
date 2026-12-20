# yehudaaadev/RustMatte

⭐ 6 · Rust · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/yehudaaadev/RustMatte) · 个人维护

**本地离线运行的 AI 图片背景移除桌面应用与 CLI**

以 Rust 为核心、基于 ONNX Runtime 的本地背景移除工具，提供 Tauri 2 + Svelte 5 桌面应用与单一 CLI 二进制。模型权重不随安装器捆绑，首次使用经用户确认后从 GitHub Releases（Hugging Face 兜底）下载并以 SHA-256 校验，也可导入本地 .onnx 文件；之后完全离线运行，可选开启不联网模式。提供 Fast（U-2-Netp）与 Balanced（BiRefNet Lite 512）两个模型档位，支持 CPU，DirectML/CoreML GPU 执行提供者在默认关闭的 gpu feature 之后。GPL-3.0-or-later，macOS/Linux 构建为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型下载确认或本地 .onnx 导入后 100% 离线运行，零遥测、不上传图片
- 两个模型档位：Fast（U-2-Netp, 4.36 MB）与 Balanced（BiRefNet Lite 512, 183 MB）
- 桌面应用含抠图队列、前后对比滑块、PNG 导出；另有 CLI 与批量模式退出码
- 支持 Apple HEIC/HEIF 解码与相机 RAW 内嵌 JPEG 预览提取

## 适用场景

- 在不上传照片的前提下本地批量去除图片背景
- 受限网络或隐私要求环境下做离线图像处理
- 用 CLI 脚本化批量抠图工作流

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L8: **Offline, privacy-first AI background remover** — built with a Rust core and ONNX Runtime. No accounts, no cloud up
> L25: RustMatte removes image backgrounds **locally** on your device. Once the AI model weights are downloaded (once, wit

## 星数曲线

```mermaid
xychart-beta
    title "yehudaaadev/RustMatte 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 57
    line [50, 53, 52, 7, 6, 6]
```

2026-12-03 50 → 2026-12-20 6（-44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `330389b0d941` · [字段定义](../../DATASET.md)*
