# vincentping/claudeFS

⭐ 21 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/vincentping/claudeFS) · [官网](https://chromewebstore.google.com/detail/claudefs/dgejoeopjlibbnbglaheaokkhmddedcf?authuser=0&hl=en) · 个人维护 · 中文 README

**把本地文件夹接入 claude.ai 的浏览器扩展：Claude 直接读写本地文件**

MV3 浏览器扩展（Chrome/Edge），通过 File System Access API 将用户授权的本地文件夹挂入 claude.ai 对话：Claude 可在聊天中列出、读取、搜索、编辑纯文本文件，写操作前弹出 diff 确认。无需桌面应用、API key 或命令行，免费版可用；扩展自身不向服务器传数据。仅支持文本类文件（图片/音频单独处理），不支持 Office 与 PDF，单文件上限 5MB。为适配 claude.ai 新版界面，扩展会使页面以桌面客户端模式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 授权一次本地文件夹后 Claude 在聊天中直接读取、搜索、编辑文件
- 所有写操作前弹出 diff 确认对话框，由用户决定是否放行
- 文件操作全部在浏览器本地完成，扩展自身不向服务器传输数据
- Chrome 应用商店与 Edge 扩展商店均可安装，也支持源码加载

## 适用场景

- 在浏览器里持续讨论本地代码、Markdown 笔记与草稿，免每次重新上传
- 让 Claude 修改本地文件并经 diff 确认后写回
- 在没有命令行环境的电脑上给 claude.ai 接入本地文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Connect a local folder to claude.ai — the "FS" stands for file system. A browser extension (MV3) for Chrome and Edge
> L9: **Who it's for:** anyone whose work lives in a pile of text files — code, Markdown, notes, drafts — and who wants to

## 星数曲线

```mermaid
xychart-beta
    title "vincentping/claudeFS 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-28 19 → 2026-12-27 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1d1d23f84280` · [字段定义](../../DATASET.md)*
