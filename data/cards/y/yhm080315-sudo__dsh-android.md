# yhm080315-sudo/dsh-android

⭐ 28 · Java · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yhm080315-sudo/dsh-android) · 个人维护 · 中文 README

**把 DeepSeek Harness 打包成免 Termux 的独立 Android 应用**

将 DSH（DeepSeek Harness）连同 Node、bash、ripgrep、coreutils 等运行时整体内嵌进一个 APK，用户装一个包即可在 Android 上运行该 agent，无需 Termux/proot/root。设备操控（截屏/点按/输入）通过无障碍+投屏、Shizuku、su 三级通道按需选择。因解包执行二进制，targetSdk 限定 28 而无法上架 Google Play；APK 约 310 MB，解压后约 1.3 GB，且为 bionic 维护十几处补丁，上游更新需重打补丁。构建需 Linux 机器上的 JDK 21 与 Android 构建工具链。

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

- Node/bash/ripgrep/coreutils 全部内嵌 APK，安装即用
- 设备操控按零安装（无障碍+投屏）、Shizuku、root 三级通道路由
- 发布 APK 提供签名证书 SHA-256 供校验真伪
- 维护完整的 Android 平台坑清单（seccomp、W^X、硬链接等）

## 适用场景

- 想在手机上直接运行 DSH agent 而不装 Termux
- 无 root 设备上实现截屏、点按等自动化操控
- 需要自签 APK 长期自行构建使用

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: 把 DeepSeek Harness（下称 DSH）打包成**独立 Android 应用**。
> L116: 4. 启动 `node dsh/lib/bin.js web --port 3220`
> L18: - 额外内置一块**设备控制接口**（截屏 / 点按 / 滑动 / 输入 / OCR / 启动应用），走 `su` 通道

## 星数曲线

```mermaid
xychart-beta
    title "yhm080315-sudo/dsh-android 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-14", "2026-12-23"]
    y-axis "stars" 23 --> 29
    line [24, 27, 26, 27, 28, 28]
```

2026-11-24 24 → 2026-12-23 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `acbd4942b74f` · [字段定义](../../DATASET.md)*
