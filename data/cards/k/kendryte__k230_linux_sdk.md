# kendryte/k230_linux_sdk

⭐ 69 · C · BSD-2-Clause · 推送 2026-12-10 · [GitHub](https://github.com/kendryte/k230_linux_sdk) · [官网](https://www.kendryte.com/zh/sdkResource/230linux) · 组织维护 · 中文 README

**K230 芯片的 Linux 系统构建 SDK，含 AI demo**

嘉楠 Kendryte K230（RISC-V，含 KPU）芯片的 Linux SDK：通过 make + defconfig 流程构建 U-Boot、Linux 内核与 Buildroot rootfs，支持生成 Debian/Ubuntu 发行版镜像，提供每日构建镜像可直接烧写 TF卡跳过编译。内置 AI Demo（如 face_detection），可经 menuconfig 启用并单独构建，部署后在设备 /root/app/ 下运行。验证环境为 Ubuntu 22.04/24.04。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- make 一键构建 U-Boot、内核与 rootfs 并产出 SD 卡镜像
- 支持生成 Debian/Ubuntu 发行版镜像
- 内置 AI Demo（人脸检测等 kmodel 应用）可单独构建与运行
- 提供每日构建镜像，跳过本地编译

## 适用场景

- 为 K230 开发板定制 Linux 系统镜像
- 在 K230 上部署运行 KPU 人脸检测等 AI demo
- 构建 Debian/Ubuntu 系统用于设备开发

## 场景标签

 · 领域:嵌入式系统/芯片 SDK

## 证据(README 行号)

> L1: # K230 Linux SDK
> L12: git clone --depth=1 https://github.com/kendryte/k230_linux_sdk.git  # Clone the source code

## 星数曲线

```mermaid
xychart-beta
    title "kendryte/k230_linux_sdk 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-22", "2026-12-03", "2026-12-12"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-13 67 → 2026-12-12 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f8db57d4bbb0` · [字段定义](../../DATASET.md)*
