# iamNCJ/MatDuet

⭐ 75 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/iamNCJ/MatDuet) · [官网](https://matduet-agent.github.io/) · 组织维护

**论文代码：从图像/文本生成可编辑程序化 Blender 材质**

ICLR 2027 论文 MatDuet 的官方代码库。将图像或文字描述转为可编辑的程序化 Blender 材质（Python 着色器程序）。机制：先用视频模型生成 81 帧观测视频，编码 agent 编写着色器节点图，diff-bpy 将 Blender 图 trace 进 PyTorch 做梯度参数拟合，外循环根据渲染评分与视觉批判修订图结构。本地运行需 Linux、Python 3.13、已登录的 Codex 或 Claude Code CLI；批量实验需 Docker、NVIDIA container runtime 与 CUDA 13 GPU。仓库从观测视频起步，上游视频生成由 VideoNeuMat 完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像/文本 → 可编辑程序化 Blender 材质（Python 着色器）
- 视频模型作为虚拟 gonioreflectometer 生成受控光照/视角观测
- diff-bpy 梯度拟合暴露参数，外循环由 agent 修订着色器图
- 支持本地单材质运行与 Harbor/Docker 批量实验

## 适用场景

- 把一张照片转成参数可调的程序化材质
- 从文字描述批量生成材质着色器
- 复现论文中的材质提取实验

## 场景标签

 · 领域:计算机图形学/材质生成

## 证据(README 行号)

> L19: **MatDuet turns an image or a text description into an editable procedural Blender material.** The output is a Pyth
> L36: The local runner uses your signed-in Codex or Claude Code CLI for both the writer and the single-turn visual critic


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f91f650623e3` · [字段定义](../../DATASET.md)*
