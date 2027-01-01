# flowork-os/agent-android

⭐ 21 · Rust · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/flowork-os/agent-android) · [官网](https://floworkos.com) · 组织维护 · 中文 README

**面向 root Android 设备的自主 AI 代理与桌面启动器**

FlowOS Mobile 将标准 Android 设备改造成自主 AI 工作站：以透明玻璃风格的启动器 APK 替换原厂桌面，并在设备上运行 Rust 静态编译的守护进程（mrflow-rs 与 connector-rs），具备 root 级执行能力。代理可检视 UI 层级树、注入触摸/手势/按键、推送媒体进相册并触发索引、管理后台进程；隐私方面提供 hosts 级广告拦截、无 GMS 依赖、零遥测声明。部署需物理设备或模拟器、Android 12+、root 权限与主机 adb，支持一键脚本与手动部署两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust musl 静态编译守护进程，设备上零依赖运行（无需 Python/Node.js）
- UI 自动化：视图层级检视、HID 注入（点击/多点触控/按键模拟）
- hosts 级 tracker 拦截与零遥测、无 GMS 设计（兼容 microG/AOSP）
- 提供一键 USB 部署脚本与手动 adb 部署两条路径

## 适用场景

- 把闲置 Android 手机改造成自主代理工作站
- 在 de-Googled AOSP 设备上使用替代桌面
- 让代理自动执行设备上的触摸与 UI 操作

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L25: **FlowOS Mobile (`agent-android`)** transforms standard Android devices into sovereign autonomous AI workstations. 
> L31: - 💎 **Optical Crystal Glass Launcher (`FlowOSLauncher.apk`):**
> L35: - 🧠 **Native Rust Agent Core (`mrflow-rs`):**

## 星数曲线

```mermaid
xychart-beta
    title "flowork-os/agent-android 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 22
    line [3, 4, 13, 14, 15, 17, 21, 21]
```

2026-12-07 3 → 2027-01-01 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8a6f622201e4` · [字段定义](../../DATASET.md)*
