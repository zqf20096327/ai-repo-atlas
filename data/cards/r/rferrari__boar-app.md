# rferrari/boar-app

⭐ 47 · C · MIT · 推送 2026-12-09 · [GitHub](https://github.com/rferrari/boar-app) · [官网](https://boarapp.com) · 个人维护

**离线手机研究助手：断网时回答问题并展示出处**

面向 Android（另有 iOS/macOS 仓库）的本地语言模型应用，将语言模型与知识库（英文/葡萄牙文百科、主题包）装到手机上，在无网络环境下回答问题，每条答案给出可点击的引用段落；也支持读取用户本地 PDF/笔记。无账号、无服务器、不依赖 Google Play Services，数据不出手机。基于 Kotlin 与 llama.cpp，MIT 许可；提供插件系统（计算器、距离、事实卡、作图、PDF 导出等）与离线 APK 打包分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型与知识库完全本地运行，支持飞行模式使用
- 每条答案附带可点击的来源引用段落
- 插件系统：计算器、距离、事实、作图、PDF 导出等
- Kotlin + llama.cpp 原生实现，MIT 许可

## 适用场景

- 飞机、野外、断网等无网络环境下查询资料
- 不上传的前提下就自己的 PDF 和笔记提问
- 为完全离线的手机设备打包离线 APK

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11:  AI that works when the internet doesn't.
> L12:  An open-source research assistant that runs on your phone and shows where every answer came from.
> L23: language model and a whole library on your phone, answers in airplane mode, and shows you the
> L34: - **Open source.** Native Kotlin on llama.cpp, MIT

## 星数曲线

```mermaid
xychart-beta
    title "rferrari/boar-app 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-29", "2026-12-10", "2026-12-11"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-11-12 44 → 2026-12-11 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e37e2204bc74` · [字段定义](../../DATASET.md)*
