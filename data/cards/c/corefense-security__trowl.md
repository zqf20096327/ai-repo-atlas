# corefense-security/trowl

⭐ 22 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/corefense-security/trowl) · 组织维护

**嵌入式 Linux 镜像构建后安全扫描器：检测加固缺口与 CVE**

Trowl 是面向嵌入式 Linux 镜像的构建后安全扫描工具：解包镜像后检查内核与用户态的加固缺口、错误配置与已知 CVE，比对 SBOM 与镜像实际内容的差异，并在提供内核源码树时为内核 CVE 赋予 VEX 状态。支持 Yocto/Buildroot 目标、多种文件系统与压缩格式、SPDX 与 CycloneDX 格式 SBOM。可选启用本地 LLM（Hugging Face 权重）生成影响摘要；提供 Docker 与 Debian/Ubuntu 安装脚本两种方式，输出 HTML/JSON/OpenVEX 报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 解包镜像检查特权二进制、内核加固、文件系统、密钥与弱加密
- SBOM 与镜像内容差异比对及 VEX 不一致检测（SPDX 2.2/3.0、CycloneDX）
- 本地 LLM 生成 CVE 影响摘要（qwen3.5-4b 默认，Apache 2.0 权重）
- 查询 NVD/OSV/CISA KEV/EPSS 等外部 CVE 数据源并缓存

## 适用场景

- 扫描 Yocto/Buildroot 构建出的固件镜像找加固缺口
- 核对 SBOM 声明与镜像实际打包内容的偏差
- 为内核 CVE 生成带 VEX 状态与 AI 摘要的报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: Trowl is a post-build security scanner for embedded Linux images. It unpacks the image and checks the kernel and use
> L30: ### Local LLM (experimental)
> L32: Trowl uses local LLM to generate impact summaries. Model weights are downloaded from Hugging Face.

## 星数曲线

```mermaid
xychart-beta
    title "corefense-security/trowl 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 15 --> 23
    line [16, 17, 18, 21, 22, 21, 22, 22]
```

2026-11-27 16 → 2026-12-26 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `88163faabe77` · [字段定义](../../DATASET.md)*
