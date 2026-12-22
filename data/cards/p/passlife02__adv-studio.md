# passlife02/adv-studio

⭐ 3 · C# · MIT · 推送 2026-11-29 · [GitHub](https://github.com/passlife02/adv-studio) · 个人维护 · 中文 README

**给视觉小说作者的 Windows 原生开发 IDE：剧本编译、预览、AI 编剧**

WPF + .NET 8 构建的 Windows 视觉小说开发应用，包含可视化剧情规划、剧情地图、演出时间轴、实时调试预览、素材管理器、AI 编剧与识图导入。自有 `.adv` 剧本编译器（AdvCore）编译为 JSON 游戏格式，由捆绑的原生 ADVPlayer.exe 运行，支持存档、回退、成就、CG 鉴赏等播放功能。AI 编剧通过填写梗概/角色/风格生成剧本并写入 story.adv；识图可读取画面生成场景。从 Release 下载安装包或源码构建，仅支持 Windows 10/11 x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 自有 .adv 剧本编译器与原生 WPF 播放器，不依赖浏览器内核
- AI 编剧调用 OpenAI Chat Completions 兼容接口生成剧本并即时编译校验
- 识图导入：AI 解析画面或本地离线识图，自动生成时间轴/场景/规划图
- 演出时间轴七轨道编辑、剧情地图与结构诊断（死路/结局检测）

## 适用场景

- 编写并导出可在 Windows 独立运行的视觉小说
- 用剧情地图与结构诊断检查分支死路和结局覆盖
- 从截图导入生成场景剧本草案
- 用演出时间轴可视化编排背景/立绘/音效事件

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: **English:** ADV Studio Native is a Windows visual-novel IDE built with WPF and .NET 8. It combines a visual plot p
> L104: - 右侧「结构诊断」：可达场景、死路、最长路线、结局；未连接 / 死路 / 长段落问题可直接点击跳到对应场景；「AI 检查结构」按当前结构给出 3 条修改建议（使用 AI 编剧页配置的接口）
> L315: AI 页面调用任意 **OpenAI Chat Completions 兼容接口**：

## 星数曲线

```mermaid
xychart-beta
    title "passlife02/adv-studio 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e1ee56774ff4` · [字段定义](../../DATASET.md)*
