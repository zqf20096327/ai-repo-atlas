# tristmeister/HEISS-UI

⭐ 96 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tristmeister/HEISS-UI) · [官网](https://heiss-ui.vercel.app/) · 个人维护

**给 ComfyUI 用户的免节点图本地前端，写提示词即可出图**

运行在既有 ComfyUI 之上的本地前端，提供提示词输入框、画廊和按模型定制的设置面板；ComfyUI 本身继续执行所有任务并保管节点、模型与输出。内置 30 个模型家族的推荐设置，导入的 ComfyUI 工作流会转为简洁控件，支持局部重绘（inpainting）、SeedVR2 一键放大、原生 2K、手机布局、Touch ID/Windows Hello 加锁的隐藏空间及 7 种界面语言。分发形式为 Windows/macOS/Linux zip 包、源码运行和 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 30 个模型家族（23 图像 + 7 视频）的开箱配置与缺失文件一键下载
- 导入 ComfyUI 工作流（API 格式最佳）自动映射为常规输入控件
- 局部重绘支持 21 个图像家族中的 18 个，无需额外节点
- 跨设备共享同一模型与画廊，PC 渲染、手机/平板查看

## 适用场景

- 不想在节点图里操作，只想写提示词等图出来
- 把已有的 ComfyUI 工作流交给家人朋友用简单界面跑
- 在手机上通过局域网访问家里 PC 的出图环境

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L19: HEISS UI sits on top of the ComfyUI you already run. You get a prompt box, a gallery and the settings that matter f
> L21: The node graph is for building workflows. HEISS UI is for the everyday loop of prompt, wait, look, tweak, and your 

## 星数曲线

```mermaid
xychart-beta
    title "tristmeister/HEISS-UI 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 84 --> 97
    line [85, 86, 88, 90, 91, 92, 93, 94, 96, 96]
```

2026-11-27 85 → 2026-12-26 96（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5c962fdf3527` · [字段定义](../../DATASET.md)*
