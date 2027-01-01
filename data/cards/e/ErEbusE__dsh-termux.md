# ErEbusE/dsh-termux

⭐ 12 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ErEbusE/dsh-termux) · 个人维护 · 中文 README

**在 Android Termux 免 root 运行 DeepSeek Harness 的安装器**

dsh-termux 是一个安装与运行环境封装项目：通过 Termux 的 glibc 运行时执行内置的官方 Linux arm64 Node.js，在 Android 上运行 DeepSeek Harness（dsh），无需 root、proot 或端侧编译，仅以少量补丁适配 Android 限制。提供一键安装脚本与 git clone 本地安装两种方式，附带 dsh update 命令管理 npm 版本、Node.js 升级与补丁集刷新，以及安装位置说明、卸载脚本和 DNS/VPN、浏览器拉起等常见问题处理。仅支持 arm64 设备，本地 npm install 建议 8GB+ 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 root、免 proot，通过 Termux glibc 运行官方 arm64 Node.js
- 预构建一键安装脚本，免编译、支持离线安装与自定义目录
- dsh update 命令统一管理 npm 版本、Node.js 原子替换与补丁集
- 补丁机制适配 Android 限制，附 PATCHES.md 说明

## 适用场景

- 在 Android 手机的 Termux 中运行 DeepSeek Harness 编码代理
- 免 root 环境下获得带 glibc 的 Node.js 运行时
- 管理 dsh 的版本更新与离线部署

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  在 Android Termux 上 免 root 运行 DeepSeek Harness（<code>dsh</code>）。
> L11: 基于 Termux 的 `glibc` 运行时直接执行内置的官方 Linux `arm64` Node.js（**无需**安装 Termux 自带的 `nodejs`），完整复用 npm 预编译原生模块，无需端侧编译，仅通过少量精
> L68: |`dsh update`|检查并刷新补丁集，再从 npm 更新 `@deepseek-ai/dsh`|

## 星数曲线

```mermaid
xychart-beta
    title "ErEbusE/dsh-termux 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-21 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7463a974ede6` · [字段定义](../../DATASET.md)*
