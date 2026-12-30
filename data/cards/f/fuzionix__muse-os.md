# fuzionix/muse-os

⭐ 163 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fuzionix/muse-os) · 个人维护

**为 Muse AI 构建的网页版桌面式 Muse Space：文件、终端、编辑器与系统状态**

Muse OS 不是真正的操作系统，而是一个在网页中模仿 OS 的桌面式 Muse Space，供 Muse 所有者查看和操作其 Muse 所在机器：文件管理器（约 75 GiB 虚拟工作区、拖拽上传、回收站、ZIP 导出）、允许列表解析的英文终端（类 Linux 命令，永不触及 shell）、带 Vim 模式的 Monaco 编辑器、多格式预览、CPU/内存/存储/运行时间的实时状态与历史图表。写入仅限于虚拟工作区，上传文件被视为数据、绝不执行。项目以文档（BUILD.md/SPEC.md）形式分发，由 Muse 按 GUIDE 一次性构建，无安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件管理器：大容量虚拟工作区、拖拽上传（单文件上限 256 MiB）、回收站与 ZIP 导出
- 类 Linux 英文终端：允许列表解析映射到预实现的安全操作，永不触及 shell
- Monaco 编辑器：多标签、语法高亮、Vim 快捷键与冲突安全保存
- 实时系统状态：CPU/内存/存储/运行时间的仪表条与历史图表

## 适用场景

- 不通过聊天逐条转发指令，直接浏览和管理 Muse 工作区中的文件
- 用类 Linux 命令的终端检查 Muse 机器的存储与资源使用
- 在 Muse 机器上直接编辑、预览文档和媒体文件
- 按 BUILD.md 指南为自己的 Muse 构建一个专属桌面 Space

## 场景标签

 · 领域:工具/虚拟桌面

## 证据(README 行号)

> L7: Every Muse runs on a real machine with substantial storage, memory, and CPU — but normally the owner cannot see that
> L10: > Muse OS is not a real operating system. It is a desktop-style Muse Space that imitates an OS in a web page. It do
> L14: > This is an unofficial community project. It is not affiliated with or endorsed by Meta. "Muse" branding and any m

## 星数曲线

```mermaid
xychart-beta
    title "fuzionix/muse-os 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 27 --> 175
    line [39, 163]
```

2026-12-28 39 → 2026-12-30 163（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `51fac2ca8c47` · [字段定义](../../DATASET.md)*
