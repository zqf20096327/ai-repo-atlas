# wangjue520/wwy-launcher

⭐ 132 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/wangjue520/wwy-launcher) · 个人维护 · 中文 README

**给不懂 Python 的用户一键部署/启动 ComfyUI 与 Forge WebUI**

Windows 桌面启动器，管理 ComfyUI 与 Forge WebUI（Neo/Classic）两类后端：一键部署（自动下载便携 Python 3.13、Git、依赖）、多实例并行（端口错开）、实例间共享模型库（按内容去重）、版本切换与回滚。附带模型下载（Civitai/liblib，断点续传+SHA256 校验）、LoRA 训练器部署、WD14 图片反推打标、生成参数读取与输出图相册管理。按 IP 归属地自动切换 GitHub 加速代理/PyPI 镜像/HF 镜像。要求 Windows 10（1803+）/11，NVIDIA 6GB+ 显存，硬盘预留 25GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零环境要求：双击 bat 自动下载便携 Python 与 Git，全自动部署
- 多实例同时运行，共享模型库按内容去重且可撤销
- 模型下载支持 Civitai/哩布哩布链接，含哈希校验与类型自动归位
- 内置 WD14 反推打标与 LoRA 训练器一键部署

## 适用场景

- 不装 Python/Git，一键部署并启动 ComfyUI 或 Forge WebUI 出图
- 在同一台机器管理多套 ComfyUI/WebUI 实例并共用模型
- 下载 LoRA 并按底模自动归类到子文件夹
- 部署 LoRA 训练器训练 SDXL 等模型的 LoRA

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L13: > **English** — WWY Launcher is a free, portable, one-click launcher and installer for **ComfyUI** and **Stable Dif
> L27: - **一键部署**：Forge Neo（推荐）/ Classic / ComfyUI，便携 Python + Git + 源码 + torch 预下载全自动

## 星数曲线

```mermaid
xychart-beta
    title "wangjue520/wwy-launcher 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 112 --> 132
    line [113, 114, 116, 119, 124, 128, 131, 131]
```

2026-12-23 113 → 2027-01-02 131（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5374a93df283` · [字段定义](../../DATASET.md)*
