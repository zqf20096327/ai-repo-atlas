# adamczhang/Brilliance

⭐ 143 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 组织维护

**AMD RDNA4 GPU 的 Windows 本地 LLM 推理服务器与桌面聊天**

面向 Windows 11 x64 与 AMD Radeon GPU 的本地 LLM 推理软件，提供 Desktop 桌面聊天与 Server API 两种版本，模型以 .rad 容器封装，推理在本地硬件完成。内置 Radiance 与 KTQ 两个推理引擎，由配置文件按模型选择；支持从应用内下载已验证模型或打开本地 .rad 文件、多卡配置、专家卸载与动态专家缓存。RDNA4 GPU 有预编译包，RDNA3 需源码构建，另有 CPU 预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Full（桌面聊天+服务器）与 Server（API 主机）两个版本，附 SHA-256 校验与升级器
- 内置 Radiance 2.14.0 与 KTQ r0.7.17 两个推理引擎，按配置自动选择
- 支持 .rad 容器模型的本地打开、验证下载与模型格式检查/转换
- 支持 1-4 张 R9700 多卡、专家卸载与动态专家缓存控制

## 适用场景

- 在 Windows 上用 AMD Radeon GPU 本地运行大模型推理
- 在局域网内架设 API 服务器供其他机器调用模型
- 离线打开本地 .rad 模型文件进行聊天

## 场景标签

`推理引擎` `聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: Run AI models on Windows 11 x64 with AMD Radeon GPUs. Chat in **Desktop**, connect an
> L16: API client, or run a **Server** for other machines on your network. Inference stays on
> L83: - **Radiance 2.14.0 and KTQ r0.7.17** are the two inference providers.
> L21: ### RDNA 4 | Radeon AI PRO R9700, RX 9070 and RX 9060 series

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 23 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 148
    line [22, 27, 31, 34, 39, 42, 52, 55, 64, 68, 74, 82, 90, 92, 97, 104, 112, 118, 120, 130, 135, 137, 137]
```

2026-12-09 22 → 2027-01-02 137（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b308d04560bc` · [字段定义](../../DATASET.md)*
