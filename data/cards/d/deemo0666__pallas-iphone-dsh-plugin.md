# deemo0666/pallas-iphone-dsh-plugin

⭐ 16 · JavaScript · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/deemo0666/pallas-iphone-dsh-plugin) · [官网](https://pallas-agent.com/features/multi-device-ai) · 个人维护

**为 Pallas Agent 用户提供 iPhone 配对与屏幕控制**

该插件在 DSH Web 中提供配对与控制安装功能：从 DSH Web 对已安装 Pallas Agent 的 iPhone 完成配对，并安装 Runner 控制组件。配对后，DSH 聊天可读取 iPhone 屏幕、点击并打开应用。安装流程包括解压 ZIP、校验 SHA256、通过 dsh plugin 命令注册插件；iPhone 端需通过 USB 连接并由开发者签名安装 Runner。每次授权仅覆盖一轮操作，需在手机上再次确认。源代码不开放，仅授权人员可查阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 DSH Web 直接对 iPhone 配对并安装控制组件
- 配对后 DSH 聊天可读取 iPhone 屏幕、点击并打开应用
- 提供配对码扫描与 USB 安装修复流程
- 附带 Tools/HostPairing 源码与打包脚本

## 适用场景

- 在 DSH 聊天中远程控制 iPhone 应用
- Mac 与 iPhone 同网段配对实现跨设备操作
- Runner 签名过期后一键修复重装

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Pair with, and install the control component on, an iPhone that already has Pallas Agent, right from DSH Web. Once p
> L11: Requires a configured DSH Web and macOS 13 or later. The iPhone package inside the plugin is Runner `1.1 (2)`. The 

## 星数曲线

```mermaid
xychart-beta
    title "deemo0666/pallas-iphone-dsh-plugin 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 15 --> 20
    line [19, 18, 17, 16, 16]
```

2026-12-12 19 → 2026-12-26 16（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `83df77c41903` · [字段定义](../../DATASET.md)*
