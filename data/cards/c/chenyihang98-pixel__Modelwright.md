# chenyihang98-pixel/Modelwright

⭐ 29 · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/chenyihang98-pixel/Modelwright) · [官网](https://chenyihang98-pixel.github.io/Modelwright/) · 个人维护 · 中文 README

**给独立游戏开发者：图/文生成3D模型并一键进Unity**

Windows 桌面应用，把 AI 3D 生成的云服务接成一条流水线：图片或文字生成 3D 模型后，本地完成减面、LOD、碰撞体、轴心尺寸等后处理，再通过 Unity 插件一键发送，自动建材质、预制体与 Animator。生成走云端，使用用户自己的 Tripo / Meshy / 腾讯混元 API 密钥，无密钥时可用内置离线演示服务。支持批量队列、资产库管理与 GLB/OBJ/STL/PLY 导出。仅支持 Windows 10/11，引擎目前只接 Unity。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图片或文字生成 3D，支持三视图/四视图设定图自动拆分
- 本地后处理：减面、LOD、碰撞体、轴心和尺寸，不消耗积分
- Unity 插件一键发送，自动建材质、预制体、LOD、碰撞体与 Animator
- 批量队列生成处理发送，支持 GLB/OBJ/STL/PLY 导出

## 适用场景

- 给自制游戏快速生成主角和角色模型并送进 Unity
- 没有建模经验时用一张立绘或一句话做出可用的 3D 资产
- 批量生成一批 3D 资产并排队做后处理

## 场景标签

 · 领域:游戏开发/3D 内容生成工具

## 证据(README 行号)

> L7:  一张图或一句话生成 3D 模型，一键送进 Unity。
> L17: AI 生成的模型拿到手一般不能直接用：面数太高，没有 LOD 和碰撞体，尺寸和轴心不对，还得自己拖进引擎建材质、做预制体。模匠把这些接成一条线，生成、减面、绑骨、加动作、进 Unity，在一个窗口里点完。
> L19: 免费。生成走云端，用你自己的 API 密钥（Tripo / Meshy / 腾讯混元），本机不用下模型权重。没有密钥也可以先用内置的演示服务把流程走一遍。

## 星数曲线

```mermaid
xychart-beta
    title "chenyihang98-pixel/Modelwright 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-12-20"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-21 27 → 2026-12-20 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e470cda7a42e` · [字段定义](../../DATASET.md)*
