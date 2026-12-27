# khalilgihub/android-black-screen-rescue

⭐ 30 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/khalilgihub/android-black-screen-rescue) · 个人维护

**黑屏安卓手机救回工具：AI 视觉代理辅助开启 USB 调试与数据备份**

面向屏幕完全损坏的安卓手机的数据恢复工具：通过 libusb 在同一 USB 句柄上同时使用 AOA 2.0 HID（虚拟触摸屏/键盘/鼠标）与 Raw MTP（拉取截图与存储），实现唤醒、滑动、输入 PIN/密码或绘制九宫格图案，并经 MTP 截图让视觉型 AI 代理代为导航设置界面，最终开启开发者选项与 USB 调试并启动 scrcpy 投屏。仅 Python 标准库，无 pip 依赖；需 Windows + Zadig 替换 WinUSB 驱动，Samsung/Pixel 重启后 BFU 状态受限。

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

- 同一 libusb 句柄双通道 AOA 2.0 HID + Raw MTP，零第三方 Python 包
- 支持 PIN/密码（全可打印 US-ASCII）与 3×3 图案锁的校准触摸绘制
- Tkinter 桌面 GUI 与 CLI 双形态，附带 AI 代理提示词文件 AI_AGENT_PROMPT.md
- 图案仅发送一次且不自动重试的安全机制

## 适用场景

- 屏幕摔坏且从未开启 USB 调试时救回手机数据
- 让视觉型 AI 代理代替盲操作导航手机设置界面
- 黑屏手机上完成 40 GB 级完整备份后再送修

## 场景标签

 · 领域:设备工具/数据恢复

## 证据(README 行号)

> L16: `phone_bridge.py` talks to **two USB protocols over the exact same `libusb` (`WinUSB`) handle** using zero third-pa
> L49: 5. **(Recommended) A vision-capable AI coding agent** — e.g. **Google Antigravity**, **Claude Code**, **Cursor**, *
> L74: Instead of manually guessing menu positions on your phone brand's Settings layout, hand this repo to any **vision-c

## 星数曲线

```mermaid
xychart-beta
    title "khalilgihub/android-black-screen-rescue 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 32
    line [4, 12, 15, 25, 26, 28, 29, 30, 30]
```

2026-12-18 4 → 2026-12-27 30（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c557abe1536c` · [字段定义](../../DATASET.md)*
