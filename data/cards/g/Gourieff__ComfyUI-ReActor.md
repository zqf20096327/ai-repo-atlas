# Gourieff/ComfyUI-ReActor

⭐ 1,427 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Gourieff/ComfyUI-ReActor) · 个人维护

**给 ComfyUI 用户的换脸扩展节点集（SFW）**

ComfyUI 的自定义节点扩展，提供基于 ReActor 的人脸替换功能，内置 NSFW 检测器以避免处理 18+ 内容。节点覆盖换脸主流程（ReActorFaceSwap）、人脸模型加载/混合/批量、人脸遮罩辅助（MaskHelper）、人脸修复（GPEN/RestoreFormer 等）及相似度检查。0.7.0 起 Core 不再依赖 Insightface 与 C++ 编译工具，支持 Numpy 2.x。通过 ComfyUI Manager 或 git clone 安装，需下载 buffalo_l、inswapper 等模型放入对应目录。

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

- 提供人脸替换、人脸模型混合、遮罩辅助与人脸修复等节点
- 内置 NSFW 裸露检测器以规避 18+ 内容
- 0.7.0 新 Core 无需 Insightface 与 C++ Build Tools
- 支持 HyperSwap/ReSwapper 模型与 DLSS5 Frame Enhancer 节点（Windows + RTX 40/50 系列）

## 适用场景

- 在 ComfyUI 工作流中对图像或视频帧做换脸
- 混合多张人脸构建自定义人脸模型
- 对换脸结果做人脸修复与画质增强

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L25: # ReActor Nodes for ComfyUI -=SFW-Friendly=-
> L27: ### The Fast and Simple Face Swap Extension Nodes for ComfyUI, based on blocked ReActor - now it has a nudity detec

## 星数曲线

```mermaid
xychart-beta
    title "Gourieff/ComfyUI-ReActor 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 1405 --> 1430
    line [1407, 1409, 1411, 1412, 1413, 1414, 1416, 1420, 1421, 1422, 1423, 1426, 1428, 1425, 1427, 1427]
```

2026-11-18 1,407 → 2026-12-17 1,427（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `45f847b3fce7` · [字段定义](../../DATASET.md)*
