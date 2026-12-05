# kendryte/k230_linux_sdk

⭐ 69 · C · BSD-2-Clause · 推送 2026-12-04 · [GitHub](https://github.com/kendryte/k230_linux_sdk) · [官网](https://www.kendryte.com/zh/sdkResource/230linux) · 组织维护 · 中文 README

**为 K230 RISC-V 芯片构建 Linux 系统镜像的 SDK**

基于 Buildroot 的 K230（Canaan/Kendryte）Linux SDK：通过 defconfig 选择配置，按 make source→make 三步构建生成可烧录 TF 卡的系统镜像，支持生成 Debian/Ubuntu 发行版镜像，并提供 U-Boot、内核、SDK 配置的重建与清理命令。附带 AI Demo 目录（默认启用 face_detection，可经 menuconfig 启用更多），demo 以 .kmodel 形式在设备 /root/app/ 下运行。首次构建耗时较长，可下载官方 daily build 镜像跳过编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键生成可烧录 TF 卡的 Linux 系统镜像
- 支持生成 Debian 与 Ubuntu 发行版镜像
- U-Boot、Linux 内核、SDK 配置均可单独重建/清理
- 内置 AI Demo（如 face_detection），基于 .kmodel 在设备端运行

## 适用场景

- 为 K230/K230d 开发板定制并构建 Linux 系统镜像
- 在 K230 设备上部署运行人脸检测等 AI demo
- 修改内核或 U-Boot 配置后快速重建
- 生成 Debian/Ubuntu 环境用于应用开发

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L1: # K230 Linux SDK
> L99: ## AI Demo

## 星数曲线

```mermaid
xychart-beta
    title "kendryte/k230_linux_sdk 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-22", "2026-12-03", "2026-12-05"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 69]
```

2026-11-02 66 → 2026-12-05 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9c512d2b9c03` · [字段定义](../../DATASET.md)*
