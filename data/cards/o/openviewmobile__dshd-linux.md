# openviewmobile/dshd-linux

⭐ 5 · Shell · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/openviewmobile/dshd-linux) · [官网](https://openviewmobile.github.io/dshd-linux/) · 组织维护

**为 Linux 用户打包分发 DeepSeek Harness 桌面客户端**

DSHD 是一个独立的打包与分发项目，将 DeepSeek Harness Desktop 以 Linux 桌面应用形式分发：提供 AppImage、deb、rpm、Flatpak 及 APT/DNF 签名仓库等 8 种主包（x86_64/aarch64），附带 GPG 签名与 SHA256 校验。应用本体为 Electron 窗口，含会话、本地工作区、插件、终端与 Office→PDF 转换（依赖 LibreOfficeKit 引擎，当前 rc 包未内置 WASM，非开箱保证）。用户需自带 API key，工作区数据留在本地。它不是上游 DeepSeek 官方应用，AUR/Nix/Gentoo/Snap 仍为源码配方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AppImage/deb/rpm/Flatpak 及签名 APT/DNF 仓库，覆盖 x86_64 与 aarch64
- 每个发布资产附 GPG 分离签名与签名 SHA256SUMS
- 自带 Electron/Node.js/Python 运行时，无需系统级安装
- 本地 Office→PDF 转换（LibreOfficeKit 路径，需引擎可用）

## 适用场景

- 在 Debian/Fedora/Arch 等 glibc 发行版上安装 DeepSeek Harness 桌面端
- 通过自备 API key 在本地桌面使用模型服务
- 需要签名验证的分发渠道以安全更新客户端

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L43: > This is an independent packaging and distribution project, not the upstream
> L30: - **Your key, your machine** — bring your own API key or provider endpoint;
> L126: The packages bundle Electron, Node.js, Python and the application runtime. The

## 星数曲线

```mermaid
xychart-beta
    title "openviewmobile/dshd-linux 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-04 3 → 2026-12-20 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `42f2170aff0b` · [字段定义](../../DATASET.md)*
