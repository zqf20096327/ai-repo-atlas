# kobaltgit/photocraft-companion

⭐ 60 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kobaltgit/photocraft-companion) · [官网](https://kobaltgit.github.io/photocraft-companion/) · 个人维护

**为 PhotoCraft 图像编辑器提供本地 AI 抠图/填充/超分的伴侣插件平台**

Rust 编写的 PhotoCraft（开源 Photoshop 重实现）伴侣程序：通过 JSON-RPC 套接字（端口 18492）与系统剪贴板，在打开画布的活动图层上就地执行神经网络工具，绕过内置 Wasm 沙箱无 GPU 的限制。本地 ONNX Runtime + DirectML GPU 推理，内置 RMBG-1.4 背景移除、LaMa 生成填充、Real-ESRGAN 2x 超分；提供 egui 悬浮工具条、声明式 plugin.json 工作流引擎、.pcpl 包格式与应用内插件市场。Windows/macOS/Linux 提供安装包与便携包；DirectML 不支持的算子自动回退 CPU。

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

- 本地 DirectML GPU 推理，运行 RMBG-1.4 背景移除、LaMa 对象移除、Real-ESRGAN 超分
- JSON-RPC 就地画布执行，无需手动保存/重开文件
- 声明式 plugin.json 工作流：变量插值、条件分支、Rhai 沙箱脚本
- 应用内插件市场：一键安装 .pcpl 包并热重载，模型权重随插件自包含（SHA-256 校验）

## 适用场景

- 在 PhotoCraft 中一键抠出主体或移除不需要的物体
- 给老照片/低分辨率画布做 2x 放大
- 编写 JSON 声明式宏把多个滤镜与图层操作串成工作流
- 从市场安装社区插件扩展编辑器功能

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L19: **Extensible plugin ecosystem, local neural tools, and interactive overlay palette for the PhotoCraft graphics edit
> L30: - **In-Place Canvas Execution:** Neural background removal, color filters, and custom macro actions execute directl
> L50: - ✂️ **In-Place AI Tools & Neural Computer Vision (Zero-Core Architecture):**

## 星数曲线

```mermaid
xychart-beta
    title "kobaltgit/photocraft-companion 星数(近 21 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 10 --> 64
    line [20, 22, 24, 28, 29, 14, 38, 40, 44, 45, 46, 47, 48, 50, 51, 52, 57, 58, 59, 60, 60]
```

2026-10-29 20 → 2026-12-01 60（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f851ee9c50f9` · [字段定义](../../DATASET.md)*
