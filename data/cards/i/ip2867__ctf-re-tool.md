# ip2867/ctf-re-tool

⭐ 24 · JavaScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/ip2867/ctf-re-tool) · [官网](https://github.com/ip2867/ctf-re-tool/releases) · 个人维护 · 中文 README

**CTF 逆向 AI 解题工作台：AI 驱动工具循环求解逆向题**

基于 Electron 的 Windows 桌面应用，把静态分析、动态 Hook、算法还原、本地验证串成 AI 自主驱动的流水线，通过 MCP 接入 IDA/JEB/Burp。内置 64 个 AI 可调用工具、方法论 Skills 与结构化知识库（按题目特征检索并注入上下文）；AI 输出的 flag 须经本地 Python 复现脚本验证并标注状态。本体是调度框架，IDA/JEB 等外部商业工具需用户自行配置路径；依赖 Anthropic 兼容接口的 API Key。提供便携版单文件 exe，源码可用 npm 打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 工具循环 + 四阶段推进（收集→定位算法→本地验证→结论）
- MCP 接入 IDA/JEB/Burp，64 个 AI 可调用工具
- 每个 flag 附 [VERIFY] 契约，本地脚本复现后才标已验证
- 结构化知识库（64 篇条目）+ 经验自进化入库

## 适用场景

- CTF 竞赛中求解 APK/PE/ELF/PYC 等逆向题
- 授权渗透测试中的固件与 JS 逆向分析
- 沉淀个人解题经验为可检索的攻击链知识库

## 场景标签

`网络安全` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: 一个基于 Electron 的 **CTF 逆向 AI 解题工作台**（Windows 桌面应用）。把「静态分析 → 动态 Hook → 算法还原 → 本地验证」串成一条 AI 可自主驱动的流水线，并通过 MCP 实时接入 **ID
> L10: 设计原则：**AI 是解题主体，工具提供能力**。不是把功能堆在一起，而是让 AI 在解题过程中真正调用工具、识别算法、验证结论。
> L14: - **AI 工具循环（Tool-Use）**：AI 自主调用 JEB/IDA/Frida/Python 等工具反复推进，而不是一次性问答；分阶段提示词（①收集 → ②定位算法 → ③写脚本本地验证 → ④结论）。

## 星数曲线

```mermaid
xychart-beta
    title "ip2867/ctf-re-tool 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 20 --> 25
    line [21, 22, 24]
```

2026-11-25 21 → 2026-12-24 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ce1ccda633a4` · [字段定义](../../DATASET.md)*
