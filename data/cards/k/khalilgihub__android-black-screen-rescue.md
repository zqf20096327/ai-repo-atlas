# khalilgihub/android-black-screen-rescue

⭐ 29 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/khalilgihub/android-black-screen-rescue) · 个人维护

**盲屏安卓手机救援工具：AI/手动开启 USB 调试救数据**

通过单一 libusb 句柄同时走 AOA 2.0 HID 与 Raw MTP 双通道的 Python 脚本 phone_bridge.py：向黑屏手机发送按键、锁屏密码与设置导航，并拉取实时截图到 latest.png，从而在无 ADB、无 HDMI、无 TalkBack 的前提下开启开发者选项与 USB 调试，最终用 scrcpy 投屏并用 adb pull 备份数据。可交给具备视觉能力的 AI 编码代理自动执行，也可按手动步骤逐步操作。仅支持 Windows（需 Zadig 换驱动），Linux/macOS 需原生 libusb。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 libusb 句柄并发 AOA 2.0 HID + Raw MTP 双通道，无第三方 Python 包
- 按步截图 latest.png 使黑屏手机界面可视化
- 可交给视觉型 AI 编码代理按 AI_AGENT_PROMPT.md 自动导航设置界面
- approve-rsa 自动完成 RSA 授权弹窗确认并校验 adb devices

## 适用场景

- 屏幕完全损坏且从未开启 USB 调试的安卓手机数据救援
- 无 HDMI 输出的手机外接电脑投屏与鼠标键盘操作
- 解锁密码输入后截图确认界面再继续操作
- 救回前备份相机照片、截图等目录

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: `phone_bridge.py` talks to **two USB protocols over the exact same `libusb` (`WinUSB`) handle** using zero third-pa
> L38: 5. **(Recommended) A vision-capable AI coding agent** — e.g. **Google Antigravity**, **Claude Code**, **Cursor**, *
> L53: ## Manual Step-by-Step Guide (No AI Required)

## 星数曲线

```mermaid
xychart-beta
    title "khalilgihub/android-black-screen-rescue 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 31
    line [4, 12, 15, 25, 26, 28, 29]
```

2026-12-18 4 → 2026-12-25 29（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b982e051a5f4` · [字段定义](../../DATASET.md)*
