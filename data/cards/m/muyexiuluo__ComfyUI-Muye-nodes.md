# muyexiuluo/ComfyUI-Muye-nodes

⭐ 104 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/muyexiuluo/ComfyUI-Muye-nodes) · 个人维护 · 中文 README

**ComfyUI 自定义节点合集：图像/面部/音频等实用工具**

面向 ComfyUI 用户提供的一组自定义节点，覆盖音频转换、面部检测与粘贴、文件读写、图像处理（水印、缩放、拼接、混合）、H3 提示词生成、遮罩操作、文本处理及通用工具（数学计算、显存释放、尺寸选择）。安装方式为 ComfyUI Manager 搜索或 git clone 到 custom_nodes 目录。面部功能基于 RetinaFace/AgeGender ONNX 模型，首次运行自动下载权重；H3 提示词生成仅依赖 ComfyUI 自带环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面部选择器基于 RetinaFace 检测 + 5 点关键点，支持性别/年龄预测与旋转扶正
- H3 提示词生成节点支持参考图/视频/音频输入，输出可直接生成视频的提示词
- 宫格图像拼接最多 16 路，自动剔除黑帧并按最方正布局
- 仅 ComfyUI 自带环境（comfy_api/torch），无额外 pip 依赖

## 适用场景

- 视频生成工作流中做对口型/数字人的音频 FPS 计算
- 人像批量处理：检测、筛选、贴回面部
- 多参考图宫格总览与批量结果对比
- ComfyUI 工作流中的文本批处理与分辨率计算

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: 全中文实现的 ComfyUI 实用节点合集：音频、面部、文件、图像、H3 提示词、遮罩、文本、工具。
> L62: 在 ComfyUI Manager 中搜索 "muye"，点击安装即可。

## 星数曲线

```mermaid
xychart-beta
    title "muyexiuluo/ComfyUI-Muye-nodes 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-30", "2027-01-02"]
    y-axis "stars" 99 --> 105
    line [100, 101, 102, 103, 104, 104]
```

2026-12-04 100 → 2027-01-02 104（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d7474a7a0187` · [字段定义](../../DATASET.md)*
