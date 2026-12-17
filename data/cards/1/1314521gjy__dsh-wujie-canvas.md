# 1314521gjy/dsh-wujie-canvas

⭐ 4 · JavaScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/1314521gjy/dsh-wujie-canvas) · 个人维护 · 中文 README

**把无界画布接入 DeepSeek Harness 的左侧栏无限画布插件**

DeepSeek Harness 插件，将无界画布前端打包内嵌，通过仅回环地址的本地服务器（默认 127.0.0.1:8294）提供左侧栏画布页面，并代理本地 ComfyUI 网关。本构建刻意去掉画布自带的内置 Agent 与 AI 助手插件，改为向 DSH Agent 暴露 5 个画布工具（状态、部署检查、启动工作台、读取状态、应用操作与运行生成），另附部署引导技能。要求本地已安装无界工作台与 ComfyUI；插件本身不打包 ComfyUI、CUDA、模型或 API key。项目数据存于浏览器存储且按 origin 隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向 DSH Agent 暴露 5 个画布操作工具（含运行生成）
- 内嵌仅回环服务器与本地 ComfyUI 网关代理
- 附 wujie-canvas-deploy 技能支持首次部署或修复引导
- 工作台启动为显式操作，不自动启动

## 适用场景

- 在 DeepSeek Harness 左侧栏使用无限画布
- 让 DSH Agent 代为操作画布节点并运行生成
- 引导完成或修复本地无界工作台部署

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L46:  - `wujie_canvas_apply_ops` — add/update/delete nodes, connect nodes, select, set viewport, run generation
> L5: A left-sidebar canvas page for DSH. The plugin bundles the production 无界画布 front-end, starts a loopback-only server 

## 星数曲线

```mermaid
xychart-beta
    title "1314521gjy/dsh-wujie-canvas 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-13", "2026-12-17"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-17 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `ae1ea46341f0` · [字段定义](../../DATASET.md)*
