# Gourieff/ComfyUI-ReActor

⭐ 1,426 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Gourieff/ComfyUI-ReActor) · 个人维护

**ComfyUI 换脸扩展节点：在图像/视频工作流中替换人脸**

ComfyUI 的自定义节点集，提供人脸替换及配套功能：加载/构建/混合人脸模型、换脸强度设置、人脸遮罩辅助、人脸修复（GPEN/CodeFormer/RestoreFormer 等）、人脸相似度检查、NSFW 检测器（SFW 定位）。0.7.0 起新核心不再依赖 Insightface 与 C++ Build Tools，支持 HyperSwap/ReSwapper 模型，另提供 DLSS5 Frame Enhancer 与 Cinematic Enhancer 等增强节点。安装方式为 ComfyUI Manager 或 git clone 后运行安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供换脸、人脸修复、遮罩辅助、相似度检查等系列节点
- 内置 NSFW 检测器，定位 SFW 使用场景
- 0.7.0 核心不再需要 Insightface 与 C++ Build Tools
- 支持 safetensors 人脸模型保存与多种换脸/修复模型

## 适用场景

- 在 ComfyUI 工作流中对生成图像做人脸替换
- 为换脸视频帧做修复与增强后处理
- 构建并复用自定义混合人脸模型

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L27: ### The Fast and Simple Face Swap Extension Nodes for ComfyUI, based on blocked ReActor - now it has a nudity detec
> L64: - 💥 **Big Update! ☢ New ReActor Core!** ✅ No `Insightface` required! ✅ No `C++ Build Tools` required! ✅ Instalation
> L252:  - (ComfyUI Manager) Open ComfyUI Manager, click "Install Custom Nodes", type "ReActor" in the "Search" field and 

## 星数曲线

```mermaid
xychart-beta
    title "Gourieff/ComfyUI-ReActor 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1400 --> 1428
    line [1402, 1404, 1403, 1405, 1404, 1407, 1409, 1411, 1412, 1413, 1414, 1416, 1420, 1421, 1422, 1423, 1426, 1426]
```

2026-11-08 1,402 → 2026-12-08 1,426（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `bd35d95934f3` · [字段定义](../../DATASET.md)*
