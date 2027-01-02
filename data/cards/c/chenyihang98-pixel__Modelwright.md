# chenyihang98-pixel/Modelwright

⭐ 29 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/chenyihang98-pixel/Modelwright) · [官网](https://chenyihang98-pixel.github.io/Modelwright/) · 个人维护 · 中文 README

**给游戏开发者：图/文生成3D模型并一键送进Unity**

Windows 桌面应用（Electron），把 AI 生成 3D 模型到进 Unity 的流程接成一条线：图片或文字生成、三视图/四视图自动拆分、本地减面/LOD/碰撞体/轴心处理、云端绑骨、动作设计台调动作、Unity 插件一键发送并生成材质/预制体/Animator。生成走云端，需自备 Tripo / Meshy / 腾讯混元的 API 密钥，本机不下模型权重；无密钥可用内置离线演示服务走通流程。引擎目前只接 Unity，仅 Windows 10/11。源码按 MIT 许可公开。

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

- 图片/文字生成 3D，三视图四视图设定图自动拆开
- 本地后处理：减面、LOD、碰撞体、轴心尺寸按预设一次完成，不花积分
- 云端绑骨与动作设计台，可导入 Mixamo 动作
- Unity 插件一键发送，材质/预制体/Animator 自动建好

## 适用场景

- 给自制游戏快速产出可用的 3D 角色资产
- 把立绘或设定图变成能进 Unity 场景的模型
- 本地完成减面、LOD、碰撞体等引擎前处理
- 批量排队生成和处理 3D 资产

## 场景标签

 · 领域:游戏开发/AI 3D 资产生成

## 证据(README 行号)

> L7:  一张图或一句话生成 3D 模型，一键送进 Unity。
> L17: AI 生成的模型拿到手一般不能直接用：面数太高，没有 LOD 和碰撞体，尺寸和轴心不对，还得自己拖进引擎建材质、做预制体。模匠把这些接成一条线，生成、减面、绑骨、加动作、进 Unity，在一个窗口里点完。
> L19: 免费，开源。生成走云端，用你自己的 API 密钥（Tripo / Meshy / 腾讯混元），本机不用下模型权重。没有密钥也可以先用内置的演示服务把流程走一遍。

## 星数曲线

```mermaid
xychart-beta
    title "chenyihang98-pixel/Modelwright 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-04 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b99deb43a27b` · [字段定义](../../DATASET.md)*
