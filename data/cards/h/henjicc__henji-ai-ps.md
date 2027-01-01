# henjicc/henji-ai-ps

⭐ 42 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/henjicc/henji-ai-ps) · [官网](https://henjicc.com/t/henji-ai-ps/) · 个人维护 · 中文 README

**PS 的 AI 生图/精修插件：云端 API 或本地 ComfyUI 出图**

面向 Photoshop 用户的开源免费 AI 图像生成与修图插件，采用纯 Go 原生 GPU 悬浮窗加 C++ 桥接插件架构，无需 WebView2、UXP 与 Creative Cloud 登录，支持 PS 2021–2026+。功能含文生图、多图参考、选区局部重绘、AI 扩图、消除画笔、超分放大、图层拆分与 ComfyUI 工作流双向同步；生成渠道为自填云端 API Key 或本机 ComfyUI，Key 存于系统凭据管理器且请求不经中转服务器。提供 Windows/macOS 安装包及开发构建说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文生图、局部重绘、扩图、消除、超分、图层拆分一体化
- 原生 GPU 悬浮窗，无需 WebView2/UXP/Creative Cloud 登录
- 云端 API Key 直连或本地 ComfyUI 工作流双向联动
- 桌面安装器含 ComfyUI 模型管家与魔搭断点续传下载

## 适用场景

- 在 PS 内直接文生图或对选区局部重绘
- 用本机 ComfyUI 工作流出图并同步到 PS 面板
- AI 扩图、消除画笔、超分放大等修图操作
- 无独立显卡时仅用云端 API Key 创作

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L24: **痕迹 AI · Photoshop 版** 是一款免费开源的 Adobe Photoshop AI 图像生成与修图工具。
> L42:  - 自带 API Key 直连多家主流云端生图、修图与润色服务商，未配置密钥的服务商自动收纳；支持附带参考画面的流式 AI 提示词润色与一键撤回，无中间加价与抽成。
> L44:  - 搭配开源配套节点 ComfyUI-Henjicc，在 ComfyUI 保存的工作流自动同步至 Photoshop，并按分类自动路由到对应「创作 / 扩图 / 消除 / 放大 / 图层拆分」面板。

## 星数曲线

```mermaid
xychart-beta
    title "henjicc/henji-ai-ps 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 44
    line [19, 42]
```

2026-12-31 19 → 2027-01-01 42（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bf03babad9a1` · [字段定义](../../DATASET.md)*
