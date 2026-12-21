# xhzq233/ios-use

⭐ 24 · Swift · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/xhzq233/ios-use) · 个人维护

**终端中的 iOS UI 自动化 CLI：用 AI 或脚本控制 iPhone 应用**

基于轻量 XCTest TCP 驱动的 iOS UI 自动化命令行工具，可驱动真机 iPhone、模拟器与受支持的 iPhone 应用，暴露精简的 accessibility tree、语义操作、JSON 输出、截图、日志、代理抓包与多设备操作。真机发布使用无需 Xcode，支持免费 Apple 开发者签名（七天续签）。macOS 后端经 Catalyst 运行未加密 arm64 iPhone 应用并内置 Frida；Linux x86_64 提供远程客户端静态二进制。安装器默认生成 agent skill 链接，供 AI agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 XCTest TCP 驱动的 accessibility tree 与语义化操作（按元素名 tap）
- 支持真机、模拟器与 Mac App 三种后端，真机使用无需 Xcode
- JSON 输出、截图、日志、代理抓包与多设备操作
- 安装器自动创建 ~/.agents/skills/ios-use 的 agent skill 链接

## 适用场景

- 在终端用 AI agent 或少量代码自动化 iPhone 应用操作
- 对 iOS 应用做 UI 测试与调试（含 Frida hook）
- Linux 服务器远程操作 iOS 设备服务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Control iPhone apps with AI or a few lines of code.
> L45: By default, the installer links `~/.agents/skills/ios-use` to
> L23: `ios-use` drives real iPhones, Simulators, and supported iPhone Apps on Apple

## 星数曲线

```mermaid
xychart-beta
    title "xhzq233/ios-use 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-22 24 → 2026-12-21 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `aeb44259fc62` · [字段定义](../../DATASET.md)*
