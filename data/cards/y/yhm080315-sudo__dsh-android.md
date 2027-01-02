# yhm080315-sudo/dsh-android

⭐ 28 · Java · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yhm080315-sudo/dsh-android) · 个人维护 · 中文 README

**把 DeepSeek Harness 打包成免 Termux 的独立 Android APK**

将 DeepSeek Harness（Node.js 编码 agent）与其运行时（Node、bash、ripgrep、coreutils，Termux bionic 构建）全部内嵌进单个 APK，用户安装即用，无需 Termux/proot/root/电脑。设备操控（截屏、点按、输入、OCR、启动应用）按门槛分三级通道：无障碍+投屏、Shizuku、root。文档详述 seccomp 杀 glibc、targetSdk 28 导致无法上架 Google Play 等平台适配取舍；需自行从 Linux 构建机手工打包（aapt2+javac+D8 流程），解压后约 1.3 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时（Node/bash/ripgrep/coreutils）全部内嵌 APK，免 Termux/proot/root
- 设备控制接口按操作类型路由：无障碍+投屏 / Shizuku / su 三通道
- 完整 Android 平台适配踩坑记录（seccomp、W^X、硬链接、dx 丢类等）
- WebView 加载与桌面端同源的 DSH Web 界面，支持插件侧载与主题配置

## 适用场景

- 在无 root 的安卓手机上直接运行 DeepSeek 编码 agent
- 不想折腾 Termux 环境、希望装个 APK 就用 agent 的用户
- 参考其平台坑清单做 Android 上跑 Linux/Node 负载的移植工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4: 把 DeepSeek Harness（下称 DSH）打包成**独立 Android 应用**。
> L22: - 额外内置一块**设备控制接口**（截屏 / 点按 / 滑动 / 输入 / OCR / 启动应用），走 `su` 通道
> L120: 4. 启动 `node dsh/lib/bin.js web --port 3220`

## 星数曲线

```mermaid
xychart-beta
    title "yhm080315-sudo/dsh-android 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-14", "2027-01-02"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-12-03 26 → 2027-01-02 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9b316b6adca1` · [字段定义](../../DATASET.md)*
