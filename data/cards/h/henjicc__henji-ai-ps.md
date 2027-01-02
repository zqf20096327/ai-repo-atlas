# henjicc/henji-ai-ps

⭐ 53 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/henjicc/henji-ai-ps) · [官网](https://henjicc.com/t/henji-ai-ps/) · 个人维护 · 中文 README

**给 PS 用户的 AI 生图与局部精修插件，可接云端或本地 ComfyUI**

面向 Photoshop 用户的免费开源 AI 图像生成与修图插件：在 PS 内提供文生图、选区局部重绘、AI 扩图、消除画笔、超分放大与图层拆分等功能。架构上用 Go 原生 GPU 悬浮窗加 C++ 桥接插件，不依赖 WebView2 与 Creative Cloud 登录。创作渠道二选一：自带 API Key 直连云端服务商，或连接本机 ComfyUI（配套 ComfyUI-Henjicc 节点）零抽成运行本地模型，本地 ComfyUI 为可选组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文生图、局部重绘、扩图、消除、超分、图层拆分一体化的 PS 内面板
- 云服务商 API Key 直连，请求不经作者中转服务器
- 配套 ComfyUI-Henjicc 节点实现本地工作流双向同步，支持多 LoRA 与显存自适应
- 纯原生 GPU 悬浮窗，兼容官方版与便携版 PS 2021–2026+

## 适用场景

- 在设计工作流中直接在 Photoshop 内生成和精修图像
- 用本机 ComfyUI 工作流零抽成进行本地生图
- 对旧素材做扩图、消除或超分放大

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L24: **痕迹 AI · Photoshop 版** 是一款免费开源的 Adobe Photoshop AI 图像生成与修图工具。
> L26: 采用**纯原生 GPU 悬浮窗 + 原生 C++ 桥接插件**架构，无需 WebView2、UXP 与 Creative Cloud 登录，开箱支持 **Photoshop 2021–2026+**；把**文生图、多图参考、选区局
> L134: 完全可以。插件内置多家云端生图、局部精修、扩图、消除、放大、拆层与提示词润色服务商，仅填自己的 API Key 即可使用；本地 ComfyUI 为可选免费扩展。

## 星数曲线

```mermaid
xychart-beta
    title "henjicc/henji-ai-ps 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 44
    line [19, 42, 42]
```

2026-12-31 19 → 2027-01-02 42（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `383e47539e92` · [字段定义](../../DATASET.md)*
