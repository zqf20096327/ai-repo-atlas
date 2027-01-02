# shimis-8888/muse-os-dafeiyu

⭐ 9 · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/shimis-8888/muse-os-dafeiyu) · 个人维护 · 中文 README

**为 Muse 打造的桌面式虚拟空间：网盘+便签桌面+行情+通知+监控**

一个模仿桌面操作系统的 Muse Space 规格/模板，基于 fuzionix/muse-os（MIT）整理打包：约 75 GiB 配额的文件柜网盘、便签风格桌面、菜单栏加密行情胶囊（OKX 公共接口，30 秒刷新）、苹果式通知中心（4 类别，5/15 分钟轮询）、系统监控（读 /proc 与 statfs，3 秒采样）。明确声明不是真操作系统：无 SSH、无真终端，写入限于 Space 虚拟工作区；无安装包，用户把仓库交给自己的 Muse 按 BUILD.md 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件柜网盘：拖拽上传、预览、ZIP 导出、回收站恢复，~75 GiB 虚拟配额
- 通知中心 4 类别：币安热点、价格变动、AI 情报、系统阈值，桌面打开期间 5/15 分钟轮询
- 系统监控读 /proc 与 statfs 实测，标注来源与采集时间
- 打包 12 个图标与 2 张壁纸，MIT 原版规格固化后的成品版

## 适用场景

- 把 Muse Space 改造成带网盘和系统监控的个人桌面
- 在菜单栏与通知中心跟进加密行情与币安公告
- 整理散落在聊天记录中的文件，集中预览与导出

## 场景标签

 · 领域:个人效率/桌面工具

## 证据(README 行号)

> L5: 一个给 Muse 用的桌面式空间：文件柜网盘 + 便签桌面 + 菜单栏加密行情胶囊 + 苹果式通知中心 + 系统监控。基于 fuzionix/muse-os（MIT）深度优化，把实际打磨过的布局、UI 数值、动效规格、壁纸和图标全部
> L52: > **Muse OS 大肥鱼桌面 is not a real operating system.** It is a desktop-style Muse Space that imitates an OS in a web p
> L126: Based on fuzionix/muse-os (MIT, created 2026-12-27): a desktop-style Muse Space spec (BUILD/SPEC) whose core is th

## 星数曲线

```mermaid
xychart-beta
    title "shimis-8888/muse-os-dafeiyu 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 9, 9]
```

2026-12-31 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d0e5c999c118` · [字段定义](../../DATASET.md)*
