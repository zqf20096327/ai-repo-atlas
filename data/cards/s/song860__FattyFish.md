# song860/FattyFish

⭐ 3 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/song860/FattyFish) · 个人维护 · 中文 README

**直连 DeepSeek API 的轻量安卓聊天客户端**

基于 DeepSeek API 的安卓聊天客户端，以 Capacitor 打包，浏览器端直连 API 服务、无应用后端。功能包括 6 类系统提示模板与自定义指令、可调档位的深度思考开关、多会话与分支重生成、流式回复、附件、语音输入与朗读、Markdown/KaTeX/Mermaid 渲染、中英双语与深浅主题、历史导入导出。构建需 Node.js 22.12+ 与 pnpm；安卓端要求 7.0+，APK 经 GitHub Actions 构建发布。API key 以明文存于应用私有存储，共享设备上使用有风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 类系统提示模板加自由自定义指令，保留基础身份提示
- 深度思考开关支持低/高/最高三档，回复保留生成时设置
- 多会话自动命名、消息编辑、重生成与分支
- API key 与会话数据均存本地（local storage/IndexedDB）

## 适用场景

- 在安卓手机上直连 DeepSeek API 进行对话
- 为不同场景切换学术/写作/角色扮演等提示模板
- 导出聊天历史为 ZIP 归档做备份

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A lightweight chat client built on the DeepSeek API, packaged for Android with Capacitor. The browser talks to the A
> L33: The output is written to `dist/`. The Android app is packaged from `dist/` with Capacitor, and APK builds are produ

## 星数曲线

```mermaid
xychart-beta
    title "song860/FattyFish 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `96b3b95fdeca` · [字段定义](../../DATASET.md)*
