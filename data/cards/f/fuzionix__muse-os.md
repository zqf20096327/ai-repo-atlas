# fuzionix/muse-os

⭐ 491 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fuzionix/muse-os) · 个人维护

**给 Muse AI 用户提供网页版虚拟桌面：文件、终端与系统状态管理**

一套以文档形式分发的构建指南（BUILD.md/SPEC.md），指导用户让自有的 Muse AI 按四个阶段构建一个网页版桌面式 Muse Space：大容量虚拟工作区文件管理器、拖拽上传（参考构建单文件上限 256 MiB）、白名单解析的 Linux 风格终端、带 Vim 模式的 Monaco 编辑器、多格式预览、CPU/内存/存储实时状态、回收站与 ZIP 导出。写入被限制在虚拟工作区内，无 shell/SSH/任意程序执行；MIT 许可，非官方社区项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 BUILD.md 构建指南形式分发，由 Muse 分阶段实现并按验收测试验证
- 白名单解析终端：Linux 风格命令映射到预实现安全操作，不触达 shell
- 所有操作经访问检查与策略引擎两道门槛，写入限于虚拟工作区并记录审计日志
- 注册表驱动的应用架构，新增应用无需改动 shell/窗口管理器

## 适用场景

- 让我的 Muse 为我构建一个文件管理桌面，直接整理和预览工作区文件
- 通过终端命令和编辑器直接操作 Muse 的虚拟工作区，而不必每步都在聊天中转述
- 查看 Muse 所在机器的 CPU、内存、存储使用情况与历史曲线

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L47: Muse OS is a one-time build per Muse, so it is shared as documents, not as an installable skill:
> L49: - **`BUILD.md`** — the complete build guide: decisions to confirm with the owner, the four implementation phases, s

## 星数曲线

```mermaid
xychart-beta
    title "fuzionix/muse-os 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 503
    line [39, 163, 343, 461, 461]
```

2026-12-28 39 → 2027-01-02 461（+422）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5551c778b73c` · [字段定义](../../DATASET.md)*
