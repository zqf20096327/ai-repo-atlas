# Gourieff/ComfyUI-ReActor

⭐ 1,438 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Gourieff/ComfyUI-ReActor) · 个人维护

**ComfyUI 换脸节点扩展：在图像/视频工作流中执行人脸交换**

基于 ReActor 的 ComfyUI 自定义节点集，核心功能为人脸交换，并附带人脸模型构建与加载、人脸修复（GPEN/RestoreFormer 等）、遮罩辅助、人脸相似度检测、Cinematic Enhancer 与 DLSS5 Frame Enhancer 等节点。0.7.0 起的新核心不再依赖 Insightface 与 C++ Build Tools，内置 NSFW 检测器以限制成人内容使用。通过 Comfy CLI、ComfyUI Manager 或 git clone 安装，首次运行时自动下载 buffalo_l 与 inswapper_128 模型。使用需自行承担责任（README 声明）。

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

- 人脸交换主节点及 Face Swap Extract / Face Paste Back 拆分式高清换脸工作流
- 0.7.0 新核心无需 Insightface 与 C++ Build Tools，兼容 Numpy 1.x/2.x
- 支持 Inswapper、ReSwapper、HyperSwap 等换脸模型与 GPEN 1024/2048 修复模型
- 内置 NSFW 检测器，支持 onnxruntime 的 CoreML/ROCM/CUDA12 EP

## 适用场景

- 在 ComfyUI 工作流中对生成或实拍图像做换脸
- 将多张人像混合为一个可复用的人脸模型文件
- 对换脸结果做人脸修复与画质增强后处理

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L25: # ReActor Nodes for ComfyUI -=SFW-Friendly=-
> L27: ### The Fast and Simple Face Swap Extension Nodes for ComfyUI, based on blocked ReActor - now it has a nudity detec
> L254:  - (Comfy CLI) `comfy node install comfyui-reactor`
> L256:  - (Manually) Go to `ComfyUI\custom_nodes`, open Console and run `git clone https://github.com/Gourieff/ComfyUI-Re

## 星数曲线

```mermaid
xychart-beta
    title "Gourieff/ComfyUI-ReActor 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1414 --> 1440
    line [1416, 1420, 1421, 1422, 1423, 1426, 1428, 1425, 1427, 1428, 1430, 1432, 1433, 1435, 1436, 1437, 1438, 1438]
```

2026-11-30 1,416 → 2026-12-29 1,438（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0243c94e15c1` · [字段定义](../../DATASET.md)*
