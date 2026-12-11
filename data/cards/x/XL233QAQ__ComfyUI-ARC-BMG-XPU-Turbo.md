# XL233QAQ/ComfyUI-ARC-BMG-XPU-Turbo

⭐ 3 · Python · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/XL233QAQ/ComfyUI-ARC-BMG-XPU-Turbo) · 个人维护 · 中文 README

**为 Intel Arc Battlemage 显卡加速 ComfyUI 跑 Qwen-Image 文生图**

面向在 Intel Arc Battlemage（B390/B580/B570/B770）上用 ComfyUI 生成图片的 Windows 用户：针对官方 ComfyUI 对 XPU 硬编码不支持 int8 计算、导致反量化耗时与 OOM 的问题，整合 wildersa/ComfyUI-Intel-Arc-XPU、omni_xpu_kernel 等上游项目，把 int8 GEMM 走原生 SYCL 内核。仓库本身为 MIT，不打包二进制，install.py 从上游 release 下载并校验 SHA256；提供 PowerShell 一键安装与 zip 手动安装，附带调好的 Qwen-Image 2.1 工作流和 B390 实测数据。仅在 B390、Qwen-Image 2.1 上验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 XPU 上打开原生 int8 计算，消除反量化开销与 805 MB 峰值占用
- 一条 PowerShell 命令安装，不需要 git 与手动 pip
- 自动处理 torch 2.13.0+xpu 升级、wheel 下载校验、启动参数写入
- 附带 60 节点工作流，支持 0–6 张参考图与 KV prefix 缓存

## 适用场景

- 在 B390/B580 等 Arc 显卡上跑 Qwen-Image 文生图
- 解决第二张图就报 level_zero 40 OOM 的问题
- 在 16 GB 显存内跑 2.0MP 分辨率出图
- 用带参考图的工作流做多图参考生成

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L31: 这个项目做的事很简单：**把 int8 计算在 XPU 上真正打开**，让它走原生 SYCL 内核，
> L46: - **这不是我写的加速内核。** 真正的技术全部来自下面这些开源项目，本仓库只是把它们**整合**成
> L63: **本仓库不打包任何二进制**，`install.py` 只负责从上游 release 下载并校验 SHA256。

## 星数曲线

```mermaid
xychart-beta
    title "XL233QAQ/ComfyUI-ARC-BMG-XPU-Turbo 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `66ffb0c8c5bd` · [字段定义](../../DATASET.md)*
