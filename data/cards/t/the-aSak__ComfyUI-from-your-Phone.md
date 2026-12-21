# the-aSak/ComfyUI-from-your-Phone

⭐ 8 · JavaScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/the-aSak/ComfyUI-from-your-Phone) · 个人维护

**通过 Tailscale 在手机上远程运行 ComfyUI 工作流**

一个 ComfyUI 自定义节点，内置手机端 Web 应用：在 ComfyUI 中一键共享工作流到手机，手机上可修改提示词与设置、排队生成并实时预览进度，结果自动复制到手机相册。所有流量走用户自有的 Tailscale 私有网络，无云服务、无账号、无订阅。支持图像、视频、音频乃至 LLM 文本输出，手机端具备提示词/片段库、任务队列管理和离线浏览能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键共享 ComfyUI 工作流到手机，无需额外节点或重建
- 基于 Tailscale 私有网络，无云服务、无账号、无订阅
- 队列驻留 PC 端，断线或关闭应用不影响生成
- 手机端相册、提示词库与离线浏览

## 适用场景

- 在手机上随时随地修改提示词并生成图像
- 局域网外安全访问家中 PC 上的 ComfyUI
- 用手机浏览器（PWA 安装）当作 ComfyUI 的移动遥控器

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L31: It is a ComfyUI custom node with the phone app built in. Nothing else to install on the PC.
> L92: - ComfyUI on a PC (tested with ComfyUI portable on Windows).

## 星数曲线

```mermaid
xychart-beta
    title "the-aSak/ComfyUI-from-your-Phone 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-21"]
    y-axis "stars" 3 --> 9
    line [4, 5, 6, 7, 8, 8]
```

2026-12-05 4 → 2026-12-21 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e9c7fcd66c0c` · [字段定义](../../DATASET.md)*
