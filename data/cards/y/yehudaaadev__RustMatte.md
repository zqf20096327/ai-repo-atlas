# yehudaaadev/RustMatte

⭐ 53 · Rust · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/yehudaaadev/RustMatte) · 个人维护

**本地离线的 AI 图片背景移除桌面应用与 CLI**

基于 Rust 内核与 ONNX Runtime 的背景移除工具，含 Tauri 2 + Svelte 5 桌面应用（Windows 为主）与单文件 CLI。模型权重需一次确认下载或从本地 .onnx 导入（SHA-256 校验），此后 100% 离线运行，无遥测与上传。发布 v1.0.0 提供 Fast（U-2-Netp）与 Balanced（BiRefNet Lite 512）两档模型，含批量处理、退出码规范、SHA256 校验指引；main 分支的 v1.1.0 未发布，DirectML/CoreML 等功能标为未验证。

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

- 模型下载后 100% 本地离线运行，支持本地 .onnx 导入
- 桌面 GUI：缩略图队列、Before/After 对比滑块、批量导出 PNG
- CLI 提供批量模式与退出码（0/1/2）区分成功/失败/部分失败
- 提供与 rembg、remove.bg 等工具的对比表与实测 CPU 基准数据

## 适用场景

- 在无网络环境下批量给图片抠图
- 处理含隐私内容的照片且不上传云端
- 在脚本/流水线中用 CLI 做背景移除并按退出码处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Offline, privacy-first AI background remover for desktop and CLI, built with a Rust core and ONNX Runtime.
> L17: RustMatte removes image backgrounds locally on your device. No accounts, no cloud uploads, no analytics, and no tel

## 星数曲线

```mermaid
xychart-beta
    title "yehudaaadev/RustMatte 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 49 --> 54
    line [50, 53, 53]
```

2026-12-03 50 → 2026-12-06 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `9261b5deb4fe` · [字段定义](../../DATASET.md)*
