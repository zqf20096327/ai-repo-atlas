# h4lo-void/bageo-call

⭐ 85 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/h4lo-void/bageo-call) · 个人维护 · 中文 README

**用备用 root 安卓手机接听/代打电话的 AI 电话助手**

自托管开源电话助手：将 SIM 卡放入一台 root 过的备用 Android 手机，电脑端程序通过 USB/Wi-Fi 传输通话音频并接入 Gemini Live，实现自动接听来电、识别推销与诈骗电话后拖延对话（默认 30 分钟，最长 6 小时）、按一句指令代打电话，并保存录音、逐行转录与摘要。另有免电脑的手机独立版（Magisk/KernelSU 模块，用免费 Gemini 额度）。支持 79 种内置语言、双语 SIM 分语言接听、vCard/Excel/名片导入联系人、32 个通知渠道。需备用 root 手机且 iOS 不适用。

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

- 接听真实号码来电并可代打电话，不确定时先询问用户
- 诈骗/推销电话 Stall 模式：扮演迟缓顾客拖延通话并保存录音与摘要
- 79 种内置语言，通话中跟随来电者切换语言，74 个地区的说话风格
- 提供手机独立版（免电脑）与 Docker 镜像部署方式

## 适用场景

- 用自己现有手机号接听快递、外卖等来电并代为确认时间
- 拖延诈骗与推销电话，避免泄露个人信息并留存记录
- 让 AI 代打电话订位、问店铺营业时间
- 接听来自 abroad 的多语种来电并自动翻译转录

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  AI phone assistant for your real phone number: Gemini Live answers and makes your calls.
> L116:  How Bageo works: the caller reaches your spare rooted phone over the mobile network; the phone passes the call au

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 25 --> 90
    line [30, 35, 44, 36, 51, 53, 64, 68, 70, 77, 78, 85]
```

2026-11-15 30 → 2026-12-07 85（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d46008c164e7` · [字段定义](../../DATASET.md)*
