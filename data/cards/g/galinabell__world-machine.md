# galinabell/world-machine

⭐ 616 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/galinabell/world-machine) · [官网](https://galinabell.github.io/world-machine/) · 个人维护

**给环境美术与游戏工作室的地形生成工具参考页**

该仓库是 QuadSpinner 旗下 World Machine 的 Windows 参考文档页（托管于 GitHub Pages），主题为程序化地形生成：内容覆盖 6 个操作配方（侵蚀山脉构建、坡度遮罩侵蚀、导出 Unreal 高度图、Flow Map、地形混合、宏封装）与常见问题（构建耗时、高度图导入、分辨率选择、按席位授权）。README 本身不含 AI 功能描述，主题标签中的 machine-learning 与内容不符；软件本体为商业授权产品，非本仓库分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个节点式工作流配方：Perlin Noise、Erosion、Slope Selector、Combiner 等设备用法
- 导出适配 Unreal 引擎的高度图与 Flow/Deposition 贴图（16-bit RAW/PNG）
- 给出最低/推荐系统规格（Windows 10/11、8 GB RAM、OpenGL 3.3 GPU）
- 宏（Macro）机制封装并复用设备组

## 适用场景

- 为游戏引擎（如 Unreal）生成并导出地形高度图
- 通过水力/热力侵蚀模拟制作写实山地
- 用坡度遮罩控制侵蚀作用区域
- 查询许可在共享工作站的激活规则

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L19: World Machine is a terrain generation application from QuadSpinner that combines procedural erosion simulation with
> L23: |Spec|Minimum|Recommended|
> L116: World Machine licensing is per seat and tied to the machine it activates on. Coordinate with your studio's license

## 星数曲线

```mermaid
xychart-beta
    title "galinabell/world-machine 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 147 --> 658
    line [189, 233, 338, 399, 490, 616, 616]
```

2026-12-18 189 → 2026-12-29 616（+427）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `0d8833f51655` · [字段定义](../../DATASET.md)*
