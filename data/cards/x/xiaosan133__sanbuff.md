# xiaosan133/sanbuff

⭐ 34 · Java · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/xiaosan133/sanbuff) · [官网](https://www.sanbuff.cn) · 个人维护 · 中文 README

**免 root 安卓多开沙盒 SDK 与手机端 AI Agent 运行环境**

基于 Android 应用容器虚拟化引擎的沙盒 SDK，提供免 root 多开、应用数据隔离、设备与 WebView 指纹一致性伪造、环境检测对抗、内置抓包（绕过 SSL Pinning）、Frida/Hook 接入与虚拟定位/IP 代理；同时内置 AI Agent 能力，将底层能力封装为可脚本调用的 skills，支持任务沉淀与复用、PC 工作台远程观测与 CLI 集群控制。适配 Android 10–16。仓库仅含 Java 层源码与预编译引擎，native 与服务端源码不含，需构建或二次开发需联系作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 root 多开沙盒 SDK，去符号编译后约 3 MB，示例 APK 1.2 MB
- 设备指纹与 WebView 指纹双重伪造并对齐
- 内置抓包支持绕过 SSL Pinning，支持 HTTP/1 与 HTTP/2
- AI Agent 将底层能力封装为 skills，重复任务可按 task 装配自动执行

## 适用场景

- 同一台手机多账号登录且数据相互隔离
- 修改设备指纹模拟不同机型做 App 测试
- 无 root 手机上通过 frida-gadget 做应用 hook 分析
- PC 工作台远程下发任务、批量控制多台设备

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: SanBuff 是基于新一代 Android 应用容器虚拟化引擎打造的安卓端 AI agent 应用与免 root 多开沙盒 SDK，项目具有天然的高隐蔽特性，在不额外增加反检测补丁的情况下，即可有效通过主流检测 App/SDK 
> L24: SanBuff 追求极致简洁的架构，实现了native层高度自洽，在不使用agent、设备指纹功能的情况下，在java层一个函数调用就能直接接入。
> L84: SanBuff将所有底层能力封装成可以用脚本调用的skills，面对新的网站、新的app，SanBuff在并不掌握先验知识的情况下，就能利用丰富的skills围绕用户下达的指令对新网站、app进行深入探索，强力执行任务。

## 星数曲线

```mermaid
xychart-beta
    title "xiaosan133/sanbuff 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 35
    line [25, 27, 28, 29, 31, 32, 33, 34, 34]
```

2026-12-18 25 → 2027-01-01 34（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `68b082998567` · [字段定义](../../DATASET.md)*
