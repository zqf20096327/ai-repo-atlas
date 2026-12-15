# elizaOS/eliza

⭐ 19,980 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/elizaOS/eliza) · [官网](https://elizaresearch.ai/) · 组织维护

**给开发者的开源智能体操作系统与插件框架**

Eliza v4 on Vibestack 的工作空间规格说明：定义内核、Agent 宿主、设备镜像、云服务与助手插件包，Agent 在设备端运行，云端负责身份、计费与模型访问。规格包含需求、Quint 模型及 VibeLang 与 Effect 的生成契约。构建需 Node 26、pnpm 10.24.0 与 Dafny 4.11，通过 pnpm 脚本生成契约、检查模型轨迹、验证安全义务并记录评审。README 为规格文档形式，未提供面向终端用户的功能说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 17,159 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 144,967(17 个 release)
- 平台:LINUX / ANDROID / WEB · 协议:—

## 能力要点

- 定义 kernel、agent host、设备镜像、云服务与插件包的规格结构
- Quint 模型与 VibeLang/Effect 生成契约，pnpm check 验证模型轨迹与安全义务
- 含 Android Keystore 密码恢复测试夹具与双模拟器恢复流程

## 适用场景

- 在设备端运行自主 Agent 并接入云端身份与模型服务
- 按规格验证 Agent 内核的安全义务与模型轨迹
- 开发与测试助手插件（如密码备份恢复）

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: This workspace specifies Eliza v4 on Vibestack: the kernel, the agent host,
> L5: on the device; the cloud serves identity, billing and model access. The

## 星数曲线

```mermaid
xychart-beta
    title "elizaOS/eliza 星数(近 23 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 19877 --> 19992
    line [19886, 19900, 19903, 19907, 19910, 19912, 19915, 19920, 19925, 19927, 19933, 19938, 19945, 19951, 19952, 19957, 19958, 19961, 19968, 19976, 19979, 19983, 19980]
```

2026-11-16 19,886 → 2026-12-15 19,980（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 low · 依据 README sha `809401eb5861` · [字段定义](../../DATASET.md)*
