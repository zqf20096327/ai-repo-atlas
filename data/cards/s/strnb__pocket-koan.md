# strnb/pocket-koan

⭐ 3 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/strnb/pocket-koan) · 个人维护

**在 Android 手机本地运行的 OpenCode 订阅 AI 代理客户端**

Pocket Koan 是一个 Android 应用，把代理循环完整运行在手机上：与 OpenCode 推理网关通信，项目、聊天与文件存储在本地，文件工具仅限项目目录内读写。支持 Claude/Gemini/GPT 模型（经订阅）、Python+SymPy 设备端计算、PDF/DOCX/XLSX 等文档读写与内建预览、OCR、语音输入、Bing RSS+Wikipedia 无密钥搜索。需自有 OpenCode 订阅 API key，密钥存于 Android Keystore；无云端同步，无本地 HTTP 服务器。提供 arm64 APK 与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端 Python 3 + SymPy 会话，可运行带变量持久化的计算
- 读取 PDF/DOCX/XLSX/ODT/PPTX 并内建预览，可生成 Word 与 PDF
- 文件工具限项目目录，输出工具结果视为数据而非指令
- 密钥加密于 Android Keystore，无第三方 SDK 与云备份

## 适用场景

- 在无电脑情况下用手机完成项目文件编辑与文档生成
- 在手机上调用订阅内模型进行数学计算与代码任务
- 离线优先管理本地项目、聊天记录与导出包

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Pocket Koan: агент на Android с Python, Word и веб-поиском, без сервера
> L14: Pocket Koan крутит весь агентский цикл на телефоне: общается с OpenCode, хранит проекты и чаты
> L94: |**Claude, Gemini, GPT через подписку**|✅|—|

## 星数曲线

```mermaid
xychart-beta
    title "strnb/pocket-koan 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9f78d3e739e5` · [字段定义](../../DATASET.md)*
