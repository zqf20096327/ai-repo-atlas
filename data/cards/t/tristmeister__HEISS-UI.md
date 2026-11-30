# tristmeister/HEISS-UI

⭐ 88 · JavaScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/tristmeister/HEISS-UI) · [官网](https://heiss-ui.vercel.app/) · 个人维护

**给 ComfyUI 用户的本地图像生成前端，无需节点图**

运行在用户已有 ComfyUI 之上的本地前端，ComfyUI 继续执行任务并管理节点、模型与输出，本产品提供提示框、图库与针对所选模型的设置面板。内置 30 个模型家族的推荐配置，支持导入自己的 ComfyUI 工作流（API 格式最佳）并自动映射常用输入为控件，提供 SeedVR2 一键放大、局部重绘（beta，18 个图像家族）、多设备访问与 Touch ID/Windows Hello 加锁的隐藏相册。发布包内置 Node.js 与依赖，解压后启动脚本即可在浏览器打开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个模型家族开箱即用，附制作者推荐设置
- 导入 ComfyUI 工作流自动转为控件，图在下方照常运行
- SeedVR2 一键 2K/4K 放大，含倒计时队列
- 手机布局与局域网多设备共享同一图库与模型

## 适用场景

- 在浏览器里用提示词生成图片而不搭节点图
- 把已有 ComfyUI 工作流变成简单的表单控件
- 用手机让家里的 PC 出图并查看同一图库
- 对生成图的局部做涂抹重绘

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L19: HEISS UI sits on top of the ComfyUI you already run. You get a prompt box, a gallery and the settings that matter f
> L21: The node graph is for building workflows. HEISS UI is for the everyday loop of prompt, wait, look, tweak, and your 
> L25: - **30 model families, ready to go.** From SD 1.5 and SDXL to Flux.2, Qwen-Image, Krea 2 and Wan 2.2, each with its

## 星数曲线

```mermaid
xychart-beta
    title "tristmeister/HEISS-UI 星数(近 16 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-28", "2026-11-30"]
    y-axis "stars" 66 --> 90
    line [71, 73, 74, 75, 76, 68, 80, 81, 82, 83, 84, 83, 84, 85, 86, 88]
```

2026-10-28 71 → 2026-11-30 88（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f36308214e49` · [字段定义](../../DATASET.md)*
