# h4lo-void/bageo-call

⭐ 87 · Rust · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/h4lo-void/bageo-call) · 个人维护 · 中文 README

**让 AI 用你真实手机号接听和拨打电话的自托管助手**

通过一台备用的已 root Android 手机（插你自己的 SIM 卡）和一个电脑端程序实现：Gemini Live 在响铃时接听来电、代打电话跑腿、识别推销/诈骗电话后以拖延策略缠住对方（默认 30 分钟、最长 6 小时），并保存录音、逐行转写（附翻译）与摘要。支持 72 种内置语言与 74 个地区通话风格、四类来电名单、32 个通知渠道。另有免电脑的纯手机版（Magisk/KernelSU 模块）。需备用 root Android 手机与常开电脑，iOS 与未 root 手机不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 响铃即接，首字延迟中位数约 0.43 秒
- 诈骗/推销电话 Stall Mode 拖延缠谈并留录音、转写与摘要
- 一句话指令代打电话，未覆盖的问题先在屏幕上询问用户
- 数据为本机纯文件，录音不上传服务器

## 适用场景

- 不想接快递/外卖电话时让 AI 代接并汇总要点
- 用一句指令让 AI 代为订座或询问店铺营业时间
- 让诈骗推销电话被长时间缠住而不泄露个人信息
- 海外来电按 caller 语言自动切换应答

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  AI phone assistant for your real phone number: Gemini Live answers and makes your calls.
> L116:  How Bageo works: the caller reaches your spare rooted phone over the mobile network; the phone passes the call au

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 25 --> 92
    line [30, 35, 44, 36, 51, 53, 64, 68, 70, 77, 78, 85, 86, 87, 87]
```

2026-11-15 30 → 2026-12-14 87（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6789f8f2a626` · [字段定义](../../DATASET.md)*
