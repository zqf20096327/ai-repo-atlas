# xiaoranlingfeng/ppt-master-zit

⭐ 194 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xiaoranlingfeng/ppt-master-zit) · 个人维护 · 中文 README

**ppt-master 分支：本地 ComfyUI 为 PPT 配图，无需 API Key**

ppt-master (v8.0.1, MIT) 的个人机分支，可编辑 PPTX 生成流程与上游一致，差异在图片后端：默认接入本机 ComfyUI 运行 Qwen-Image-2.1 文生图工作流，另可按 deck 切换 MOSS-Image SFT 与 Z-Image Turbo 工作流。提示词可声明透明区域以配合版式；导出后经 PDF 转换与逐页检查门；带 prompt 签名清单以支持断点续跑。使用需自装 ComfyUI 及对应模型权重文件；Qwen/MOSS 权重许可禁止未经协议的商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 ComfyUI 后端默认启用，无需 API Key，数据不出本机
- 三种本地文生图工作流可选：Qwen-Image-2.1 / MOSS-Image SFT / Z-Image Turbo
- RGBA 透明度驱动的版式控制（为幻灯片文字预留空区）
- manifest 续跑机制避免单次编辑触发全 deck 重渲染

## 适用场景

- 在无云端 API 的环境为本机生成的 PPTX 配图
- 需要可编辑 PPTX 交付且配图全本机生成的场景
- 想按 deck 切换不同本地文图模型的演示制作

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: **PPT Master + local ComfyUI image backend.** This is a personal-machine fork of ppt-master (v8.0.1, `9b53ddce`, MI
> L53: 2. Drop this folder into your agent's skills directory (e.g. `~/.hermes/skills/`, `~/.agents/skills/`), or use it w
> L56:    IMAGE_BACKEND=comfyui

## 星数曲线

```mermaid
xychart-beta
    title "xiaoranlingfeng/ppt-master-zit 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 176 --> 195
    line [177, 180, 181, 182, 185, 188, 189, 190, 191, 193, 194, 193, 194, 194]
```

2026-11-24 177 → 2026-12-23 194（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d8602190ffd1` · [字段定义](../../DATASET.md)*
