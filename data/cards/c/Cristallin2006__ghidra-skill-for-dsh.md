# Cristallin2006/ghidra-skill-for-dsh

⭐ 13 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Cristallin2006/ghidra-skill-for-dsh) · 个人维护 · 中文 README

**面向 dsh agent 的 Ghidra 逆向工程 skill 家族**

为 dsh（DeepSeek Harness）定制的逆向工程 agent skill 集合：1 个 ghidra-core 底座（Ghidra 12.x headless 常驻 daemon、rpc_driver 统一入口、doctor.py 环境自检）加 8 个场景 skill（triage/unpack/static/vuln-audit/dynamic/pwn/traffic/android-re），执行层为脚本闸门，知识存 references/ 纯数据文件。附 dsh-hooks 可选熔断钩子，按失败复盘持续硬化。安装方式为目录拷贝到 ~/.dsh/skills/ 加 venv pip 安装，依赖 JDK 21+ 与 Ghidra 12.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ghidra headless 常驻 daemon，无 Jython/GUI/MCP 依赖
- 8 场景 skill 覆盖 CTF 逆向、脱壳、漏洞审计、pwn、pcap、APK 分析
- ledger/read_views/crypto_sanity 三道脚本闸门强制落账与验证
- dsh-hooks 可选钩子实现探索/卡点/拟合熔断

## 适用场景

- CTF 逆向与 pwn 题的 agent 辅助求解
- 恶意样本分诊与二进制脱壳分析
- pcap 流量取证与隐信道还原
- Android APK 静态分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L17: 面向 dsh（DeepSeek Harness）的逆向工程 agent skill 家族：Ghidra 12.x headless 常驻 daemon（~0.2s/命令，无 Jython/GUI/MCP 依赖）+ 八场景方法论。覆
> L59: 边界规则：执行代码在 core，场景 skill 只有方法论；知识存 `references/` 可 grep 的纯数据文件，路由靠触发点指针，不建"知识库 skill"。
> L63: 0. **DSH 0.3 安装**：把九个目录复制到 `~/.dsh/skills/`（用户级）或项目的 `.dsh/skills/`；DSH 0.3.0-rc.4 的 `skill-filesystem` 会直接发现它们。旧版 

## 星数曲线

```mermaid
xychart-beta
    title "Cristallin2006/ghidra-skill-for-dsh 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `be6b51da01cf` · [字段定义](../../DATASET.md)*
