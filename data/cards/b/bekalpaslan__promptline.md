# bekalpaslan/promptline

⭐ 15 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/bekalpaslan/promptline) · [官网](https://promptline.cc) · 个人维护

**给天天用编码代理的开发者的全局热键提示词库工具**

Windows 托盘应用：按全局热键 Ctrl+Alt+V 在光标处弹出提示词库，选中即粘贴到当前应用（终端、浏览器、IDE、PR 评论框），支持 {clipboard}/{date} 等占位符把剪贴板内容嵌入模板。提示词库以 JSON pack 文件存储，可提交版本库，也可让代理生成后人工审核导入。无遥测、无账号，仅一次可关闭的更新检查。仅支持 Windows 10/11；提权窗口拒绝粘贴、热键与部分键盘布局/快捷键冲突为已知限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局热键弹出提示词库并粘贴到任意应用，剪贴板内容自动填入 {clipboard}
- pack 为纯 JSON 文件，可提交仓库或由代理生成后审核导入
- 模糊搜索、#tag/@pack/>group 过滤、置顶快捷槽与使用频度排序
- 无遥测无账号，数据全部为本地 JSON 文件

## 适用场景

- 复制报错堆栈后一键粘贴成结构化的排查提示词
- 在终端里的 Claude Code/Codex、浏览器 ChatGPT、Cursor 之间共用同一套提示词库
- 把项目专属提示词以 JSON pack 提交进仓库供团队共享

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L17: A tiny tray app for developers who run coding agents all day. Hit the
> L113: **Why not PowerToys Advanced Paste?** It runs a model over your clipboard,
> L145: - **Windows only, for now.** A macOS port is planned, with no date yet; it

## 星数曲线

```mermaid
xychart-beta
    title "bekalpaslan/promptline 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-07 15 → 2026-12-11 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f60db75efbfd` · [字段定义](../../DATASET.md)*
