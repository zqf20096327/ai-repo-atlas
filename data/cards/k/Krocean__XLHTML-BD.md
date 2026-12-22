# Krocean/XLHTML-BD

⭐ 21 · PowerShell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Krocean/XLHTML-BD) · 个人维护

**把交互式 HTML 页面嵌入 Excel 工作表并与单元格双向绑定的 AI 技能**

提供将 HTML 页面装入 .xlsm 工作簿的脚本工具（html2xl.cmd / html2xl.ps1 / portable_xlsm.py），页面在 Windows Excel 桌面版的工作表上以 WebView2（Edge 引擎）运行，并通过 data-xl 属性与 xl.get/set API 实现单元格与页面的双向读写、表格联动与目标求解调用。可通过 Claude Code、Codex、Gemini CLI 作为 agent skill 由 AI 生成页面并装入工作簿，也可不依赖 AI 拖放 HTML 直接制作。接收方无需安装任何东西；Web 版 Excel 与手机上仅显示静态图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单元格→页面、页面→单元格的双向绑定（含公式重算与选择联动）
- 生成的 .xlsm 单文件分发，接收方无需安装插件或服务器
- 支持 Claude Code / Codex / Gemini CLI 作为 AI 技能安装，也支持无 AI 的拖放制作
- Mac/Linux 上可用 Python 3.9+ 脚本生成与 Windows 相同格式的文件

## 适用场景

- 把 Excel 表格做成可滑动调节参数的交互式仪表盘
- 让 AI 根据 Excel 数据生成嵌入式 HTML 看板
- 分发单文件报表，接收方打开即见动态页面

## 场景标签

 · 领域:办公工具/数据可视化

## 证据(README 行号)

> L16: HTML 페이지를 엑셀 통합 문서(`.xlsm`) 안에 넣습니다. 뷰어를 따로 띄우는 것이 아니라 **시트 위 그 자리에서** 페이지가 돌아가고, 셀과 양방향으로 연결됩니다.
> L17: AI(Claude Code·Codex·Gemini CLI)에게 "이 엑셀 표로 눌러 보는 대시보드 만들어 줘"라고 말하면 `.xlsm` 이 나옵니다. AI 없이 HTML 을 `html2xl.cmd` 에 끌어

## 星数曲线

```mermaid
xychart-beta
    title "Krocean/XLHTML-BD 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 4 --> 22
    line [5, 12, 13, 15, 16, 18, 20, 21, 21]
```

2026-12-06 5 → 2026-12-22 21（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0fa76dbaf375` · [字段定义](../../DATASET.md)*
