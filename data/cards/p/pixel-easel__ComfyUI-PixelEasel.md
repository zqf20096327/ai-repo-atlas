# pixel-easel/ComfyUI-PixelEasel

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/pixel-easel/ComfyUI-PixelEasel) · 个人维护

**ComfyUI 节点：读取视频中人脸并改写表演生成 3D 头视频**

ComfyUI 自定义节点包，读取视频中单一人脸，用户可点击时间轴某一时刻、替换表情（手写文字描述或手动拖拽眉/眼/唇/下颌等），生成带新表演的 3D 头视频，或输出深度、法线、遮罩、landmark 等映射用于引导其他视频模型。3D 头为 Google 的 GNM（首次使用时按钮下载，54 MB）。依赖 ComfyUI 与 Python 3.11+；限制包括仅支持单人脸、长片段/大图需较多内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取视频人脸并替换指定时刻的表情，前后帧保持不变
- 手动拖拽控制眉、眼睑、唇、下颌、眼与头部姿态
- 输出 depth/normal/mask/face_parts/landmarks 映射
- 表演可保存为文件并复用于同一或另一张人脸（一张照片）

## 适用场景

- 改变视频中某时刻的人物表情而保持其余部分不变
- 用生成的 3D 头视频与映射引导其他视频模型
- 用文字描述直接编写人物表演
- 把一段表演迁移到另一张照片的人脸上

## 场景标签

`视频生成` `人脸识别` · 领域:内容生成

## 证据(README 行号)

> L3: **GNM Studio: change the acting in a video, inside ComfyUI.**
> L7: Connect a video and the node reads the face. Click a moment, click another expression, and you get a clean 3D head v

## 星数曲线

```mermaid
xychart-beta
    title "pixel-easel/ComfyUI-PixelEasel 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `c5845856ad4e` · [字段定义](../../DATASET.md)*
