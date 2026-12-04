# crimsondawnacademy-design/romtranslate-studio

⭐ 47 · Rust · MIT · 推送 2026-11-04 · [GitHub](https://github.com/crimsondawnacademy-design/romtranslate-studio) · [官网](https://romtranslate-studio.pages.dev) · 个人维护 · 中文 README

**本地运行的复古游戏 AI 翻译工具：提取、翻译、回写并导出补丁**

桌面应用，读取用户持有的 ROM 文件后按流水线工作：检测平台（支持 GBA、NDS、NES、SNES、PS1、PS2、PSP、GameCube 等格式）、提取文本、按行长度约束调用所选 AI 翻译、逐行校验占位符/控制码/字符表/长度并将不合格行自动重问、原位回写副本、导出 IPS/BPS 补丁。游戏文件不离开本机，非本地 AI 需用户明确授权。README 声明为 alpha 软件，仅一款商业 GBA 游戏经过完整流程验证，带重音字形与文本区域仍需手动设置。提供 macOS/Windows/Linux 安装包、浏览器 Demo、Rust CLI 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六步流水线：检测→提取→翻译→逐行校验（不合格自动重问）→回写→导出 IPS/BPS 补丁
- 支持 Ollama 本地模型、Codex CLI、Anthropic API 及任意 OpenAI 兼容端点
- 支持 20 余种平台格式的提取与原位回写，含 LZ77 压缩文本处理（GBA）
- 相对搜索推断自定义字符表、X-ray 可视化不可读区域、全流程 CLI 可用

## 适用场景

- 为自有的老游戏 ROM 生成可分享的翻译补丁
- 用本地 Ollama 模型离线翻译，文件不出本机
- romhacker 用相对搜索和 X-ray 分析自定义字库与文本区
- 借助 AI 编码助手编写游戏 profile 处理自动提取失败的游戏

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L24: 3. **Translates** with the AI you choose, several batches at a time, telling the model how much room each line has.
> L68: |**Ollama**|free, runs locally|Nothing leaves your computer. Small models struggle to keep lines short.|
> L133: - **Local first.** The game file stays on your computer.

## 星数曲线

```mermaid
xychart-beta
    title "crimsondawnacademy-design/romtranslate-studio 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 12 --> 50
    line [17, 18, 15, 41, 43, 44, 45, 46, 47, 47]
```

2026-11-01 17 → 2026-12-04 47（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ee16aea60170` · [字段定义](../../DATASET.md)*
