# dean-plude/NovaOS

⭐ 11 · C · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dean-plude/NovaOS) · 个人维护

**从零编写的操作系统：原生直接运行 Windows 程序**

NovaOS 是一个 x86-64 操作系统，带自有内核、驱动与桌面环境；不经 CPU 模拟直接执行未修改的 Windows .exe（64 位原生运行，32 位经自带 WoW64 层），自行实现 NT 系统调用、PE 加载器、约 115 个 Win32 系统 DLL、网络栈与 App Store。README 按开发者工具、运行时、桌面应用、游戏、图形 API 分类列出经夜间应用语料库验证的程序。以 ISO 镜像分发（live 系统+安装器），可在 QEMU、Hyper-V、Mac 虚拟机或实体 UEFI 机器上运行；从源码构建需 Linux 构建主机。文档标注兼容性差距：Steam/GOG 无法登录，Roblox 卡在反作弊。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不经 CPU 模拟原生执行未修改的 Windows .exe（64 位原生、32 位 WoW64）
- 自带 UEFI 引导器、NT 风格内核、SATA/NVMe/USB 驱动与软件渲染桌面
- 可加载未修改的 Windows .inf/.sys 驱动并按硬件 ID 匹配下载
- App Store 安装开源 Windows 程序并自动装所需运行时，支持自更新与回滚

## 适用场景

- 在 QEMU 或实体机体验不用 Wine 的 Windows 程序运行环境
- 研究 NT 系统调用、PE 加载与 Windows 驱动接口的开源实现
- 在 Linux 构建主机上从源码编译并调试整个操作系统

## 场景标签

 · 领域:操作系统/系统软件

## 证据(README 行号)

> L7: **An operating system written from scratch that runs Windows programs
> L10: NovaOS is an x86-64 operating system with its own kernel, drivers and
> L152: - **Kernel** (`kernel/`): an NT-style executive with objects and handles, processes and threads, virtual memory, s

## 星数曲线

```mermaid
xychart-beta
    title "dean-plude/NovaOS 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-18 11 → 2026-12-21 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `913920e35540` · [字段定义](../../DATASET.md)*
