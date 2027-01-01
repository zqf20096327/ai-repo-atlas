# gradetwo/yeban

⭐ 10 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/gradetwo/yeban) · [官网](https://yeban.wangda.today) · 个人维护 · 中文 README

**开源 Rust DAW，内置 MCP 工具供 AI 编曲混音**

用 Rust 编写的开源数字音频工作站（DAW），Slint 原生 GUI 之下是纯 Rust 低延迟实时音频引擎，支持 Windows/macOS/Linux。产品提供完整 MCP 工具接口（62 个工具），AI agent 可与人在桌面 GUI 旁协作作曲、编曲与混音；同时提供 CLI 路径：整曲诊断（Songmap）、响度母带、批量编辑与分轨导出、采样库编辑、音频切片、歌词导出 LRC，内置 215 个工厂预设与 VST3/CLAP 插件宿主。GPLv3 许可（附 §7 专有 CLAP 插件加载例外），安装包为未签名的 nightly 构建，采样库（9.168 GiB）不随安装包附带需另行下载，歌唱合成依赖外部 Lingren SVS 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 62 个 MCP 工具（Intent API v2），AI agent 可作曲/编曲/混音
- CLI 支持 --export-wav 母带、--apply-ops 批量编辑、--export-stems 分轨
- 215 个工厂预设与 VST3/CLAP 进程内插件宿主
- Songmap 四层（能量/频率/密度/情绪）整曲诊断与 A/B 快照对比

## 适用场景

- 让 AI agent 通过 MCP 工具在 DAW 中作曲、编曲与混音
- 命令行批量导出分轨和按响度目标做母带处理
- 编辑采样库并生成 SFZ 采样器区域
- 在 Linux/macOS/Windows 上进行 MIDI 制作与混音

## 场景标签

 · 领域:音频/音乐制作工具

## 证据(README 行号)

> L9: # 夜半 (Yeban) — a professional desktop DAW
> L11: Yeban is an open-source digital audio workstation written in Rust: a Slint native GUI on top of a pure-Rust, low-la
> L63: - **62 MCP tools** (Intent API v2) and a **VST3/CLAP plug-in host** (in-process; cross-process isolation is phase 2

## 星数曲线

```mermaid
xychart-beta
    title "gradetwo/yeban 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 11
    line [4, 10, 10]
```

2026-11-19 4 → 2027-01-01 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `05fffe9afa05` · [字段定义](../../DATASET.md)*
