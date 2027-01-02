# copylee711/dsh-computer-use

⭐ 61 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/copylee711/dsh-computer-use) · [官网](https://www.npmjs.com/package/@copylee/dsh-computer-use) · 个人维护 · 中文 README

**Windows 电脑控制插件：让 DeepSeek 模型替你操作应用与浏览器**

DeepSeek Harness 的插件，通过安装包接入 DSH 桌面版。任务由模型驱动，插件提供 UIA 语义操作、Windows 内置 OCR、Set-of-Marks 编号标图、参数化宏等能力，可打开应用、读界面、点击和输入并检查结果。提供协作/效率/静默/后台四档模式，后台模式在隐藏桌面运行桌面程序、后台标签页处理网页；密码框拒绝自动输入并脱敏，点击前核对窗口遮挡。需 Windows 10 2004+/Windows 11 与 DSH 0.2.0-rc.2 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四档工作模式，后台桌面程序运行于隐藏后台桌面，不占鼠标键盘前台
- 协作式圈画沟通：用户圈出问题发截图，AI 用 show_user 圈出待用户完成的步骤
- UIA 语义操作 + Windows 内置 OCR（Windows.Media.Ocr，无额外运行库）+ Set-of-Marks 编号标图
- 密码框硬保护（UIA IsPassword + Win32 ES_PASSWORD）与窗口遮挡 WINDOW_CHANGED 防误点

## 适用场景

- 让 AI 在后台标签页里填网页表单并读出结果，不打扰当前窗口
- 在 Word、WPS、记事本中输入整理内容并按位置保存
- 对 Canvas/自绘界面用 OCR 识别文字坐标并批量执行操作
- 报销单等重复流程保存为参数化宏一键重放

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: 在 DeepSeek Harness 里交代一个任务，让模型用你已经安装的 Windows 应用和浏览器完成它。它可以打开应用、读界面、点击和输入，也可以在操作后检查结果。你可以在屏幕上看着它做、随时暂停或接手，也可以让它在后台做：
> L43: ### 3. 后台网页：AI 自己的浏览器，或装扩展用你的浏览器
> L101: 需要 **Windows 10 2004+ 或 Windows 11**，以及 **DeepSeek Harness 0.2.0-rc.2 或更新版本**。在 DSH 桌面版的 **插件 → 添加插件** 中输入 `@copyl

## 星数曲线

```mermaid
xychart-beta
    title "copylee711/dsh-computer-use 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 52 --> 62
    line [53, 54, 53, 55, 56, 55, 56, 57, 58, 60, 61, 61]
```

2026-12-04 53 → 2027-01-02 61（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5b31bd46741c` · [字段定义](../../DATASET.md)*
