# byrishi/punchcutter

⭐ 46 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/byrishi/punchcutter) · [官网](https://byrishi.github.io/punchcutter/) · 个人维护

**给 AI agent 用的字体铸造工具：描述或拍照即生成完整字族**

punchcutter 以 skill/MCP/CLI 形式嵌入 Claude、ChatGPT、Codex 等 agent：用户用一句话描述字体风格，或打印手写表拍照上传，工具经绘制、间距、kerning、fontmake 编译、QA、AI 自检等 9 阶段产出真实字族——可变字体、TTF/OTF/WOFF2、OpenType 特性、UFO 源文件，以及每字一个自包含 HTML 的 Studio 试字应用。依赖 Python 3.10+，macOS 生成样张需 Cairo。仅支持拉丁字符，手写路线为静态印刷体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文字描述或手写照片两种输入路线生成完整字族
- 输出可变字体、静态 TTF/OTF、WOFF2、@font-face CSS 与 UFO 源
- 每字附带自包含 HTML 的 Studio 试字/字型检查应用
- 支持 skill、MCP 服务器与纯 CLI（无 AI）三种运行方式

## 适用场景

- 为品牌或项目用一句话生成专属字族
- 把手写笔记做成可安装的电脑字体
- 从 Roboto Flex 等 OFL 开源字体改造派生新字体

## 场景标签

 · 领域:设计/字体工具

## 证据(README 行号)

> L9: **A type foundry that lives inside Claude, ChatGPT, Codex and other AI agents.** Describe a typeface, or write on a 
> L123: Punchcutter ships an MCP server, so it shows up as a set of tools (`menu`, `new_font`, `build_font`, `handwriting_
> L181: macOS: the proof image and sheets need Cairo (`brew install cairo`).

## 星数曲线

```mermaid
xychart-beta
    title "byrishi/punchcutter 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 47
    line [36, 37, 38, 39, 40, 41, 42, 43, 45, 46, 46]
```

2026-12-04 36 → 2027-01-02 46（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `e8e3def9fb11` · [字段定义](../../DATASET.md)*
