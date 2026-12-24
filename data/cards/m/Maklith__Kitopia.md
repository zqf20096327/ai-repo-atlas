# Maklith/Kitopia

⭐ 29 · C# · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Maklith/Kitopia) · 个人维护 · 中文 README

**面向桌面用户的快捷键启动器与效率工具箱，含截图 OCR 与场景编排**

GPL-3.0 开源桌面效率工具箱：Alt+Space 唤起搜索，支持拼音匹配启动应用、文件与文档内容搜索（全盘搜索依赖 Everything）、PDF 预览、区域截图与标注、本地 OCR、批量重命名、局域网聊天与文件传输（Windows/Android）。可拖拽节点编排可视化 scenario。AI 相关功能以插件与可选后端提供：语义图片/文档搜索需 KitopiaSemanticSearch 插件、本地 ONNX 推理后端与本地索引；MCP 服务器默认关闭，供支持 MCP 的助手起草场景草稿，保存与运行权限分离。提供 Windows 安装包/portable zip 与 Android APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Alt+Space 快捷键启动应用、搜索文件、预览 PDF、按图片描述语义搜索
- 本地 OCR 与二维码识别（KitopiaEx），HDR 截图与录屏（KitopiaFfmpeg）
- 节点式可视化 scenario 编排，可绑定快捷键与入口
- MCP 服务器默认关闭，支持 Pi/Codex/Claude Code/Cursor/Gemini CLI 等客户端起草场景

## 适用场景

- 用快捷键统一启动应用、搜索文件并预览文档
- 截图后直接提取图内文字并翻译到剪贴板
- 在同一局域网的手机与电脑间免登录传文件
- 把重复的截图-识别-翻译流程编排为一键场景

## 场景标签

`语义搜索` `OCR` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Kitopia is an open-source (GPL-3.0) desktop productivity toolbox. Press `Alt + Space` to launch apps, search files, 
> L37: Switch between list and split preview views, match apps by Pinyin, pin favorites, or paste a path to open it. Full-
> L81: Install extensions in the plugin center and pick a local ONNX inference backend (CPU, Windows GPU, or Intel OpenVIN

## 星数曲线

```mermaid
xychart-beta
    title "Maklith/Kitopia 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-24"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-25 27 → 2026-12-24 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `798ae2e2be43` · [字段定义](../../DATASET.md)*
