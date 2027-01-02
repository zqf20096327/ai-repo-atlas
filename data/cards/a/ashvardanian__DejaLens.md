# ashvardanian/DejaLens

⭐ 164 · Swift · 推送 2026-12-25 · [GitHub](https://github.com/ashvardanian/DejaLens) · [官网](https://github.com/unum-cloud/uform) · 个人维护

**iOS/Android 相机应用：实时拍摄匹配本机相册中的照片**

一个本机运行的照片语义搜索相机应用：对准物体实时拍摄，在本地相库中检索外观相似的照片；单点按住可冻结画面使匹配结果停留在屏幕上。设计目标为全程端侧处理，照片、短语与相机帧不上传、不保存相机帧；同时比较整图与局部区域。底层使用 UForm 生成向量、USearch 检索、NumKong 做数值运算。iOS 用 Swift/SwiftUI，Android 用 Kotlin/Compose。已知限制包括 Android 端尚不能执行匹配、需自行放置模型 checkpoint。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 端侧运行：照片、短语与相机帧不上传
- 整图与局部区域同时参与匹配
- 单点冻结画面，匹配结果随移动保持显示
- iOS 与 Android 双端原生实现

## 适用场景

- 对着眼前的物体实时找出手机里拍过的同款照片
- 不联网、不上传的前提下做本地相册语义搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: __DéjàLens__ is a camera that finds photos you already have.
> L11: - Everything happens on the phone, so your photos, phrases and camera frames are never uploaded.
> L31: - UForm, in C++, turns photos, frames and phrases into comparable vectors.

## 星数曲线

```mermaid
xychart-beta
    title "ashvardanian/DejaLens 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 162 --> 165
    line [163, 164, 164]
```

2026-12-25 163 → 2027-01-02 164（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `57d5407d39ef` · [字段定义](../../DATASET.md)*
