# kobaltgit/photocraft-companion

⭐ 75 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kobaltgit/photocraft-companion) · [官网](https://kobaltgit.github.io/photocraft-companion/) · 个人维护

**为 PhotoCraft 图像编辑器提供本地 AI 工具与插件生态的伴侣应用**

面向开源 Rust 图像编辑器 PhotoCraft 的伴侣程序：通过 JSON-RPC 本地套接字（端口 18492）与系统剪贴板对活动图层就地执行神经背景去除、生成填充、2x 超分辨率等模型推理，绕过内置 Wasm 沙箱无 GPU 权限的限制。采用 DirectML（DirectX 12）本地推理并支持 CPU 回退，模型权重存于插件目录并由应用内下载器按 SHA-256 校验获取。提供 egui 浮动工具条、零代码 JSON 声明式插件引擎、Rhai 脚本窗口、插件市场热加载、15 种 UI 语言及 Windows/macOS/Linux 安装包与便携包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 DirectML GPU 推理（ONNX Runtime），不支持的算子自动回退 CPU
- RMBG-1.4 背景去除、LaMa 生成填充、Real-ESRGAN 2x 超分辨率，画布图层就地执行
- 零代码 plugin.json 声明式工作流引擎与 .pcpl 插件包（<1KB，模型权重自包含）
- 应用内插件市场：GitHub Releases 目录浏览、一键安装、热重载

## 适用场景

- 在 PhotoCraft 中一键去除图片背景或抹除杂物
- 给打开的大画布做 2x 放大而不必导出文件
- 为 PhotoCraft 编写和分发声明式 AI 插件
- 通过浮动工具条在画布上方快速调用图像工具

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L19: **Extensible plugin ecosystem, local neural tools, and interactive overlay palette for the PhotoCraft graphics edit
> L50: - ✂️ **In-Place AI Tools & Neural Computer Vision (Zero-Core Architecture):**
> L54:  - **Resilient AI Runtime:** Hardware-accelerated **DirectML (DirectX 12 GPU)** with automatic transparent fallback

## 星数曲线

```mermaid
xychart-beta
    title "kobaltgit/photocraft-companion 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 50 --> 77
    line [52, 57, 58, 59, 60, 61, 64, 65, 66, 67, 68, 69, 70, 72, 73, 74, 75, 75]
```

2026-11-25 52 → 2026-12-24 75（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7ba556eef655` · [字段定义](../../DATASET.md)*
