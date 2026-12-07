# 3462974075-jpg/chaoxing-homework-assistant

⭐ 27 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/3462974075-jpg/chaoxing-homework-assistant) · 个人维护 · 中文 README

**学习通学生用户：AI 自动作答并提交作业**

面向 Windows 的绿色免安装桌面工具，自动登录学习通、检索未完成作业，调用 DeepSeek 完成客观题作答、主观题撰写与附件题 Word 文档生成并上传；图片/公式题通过 OCR 与视觉识别解题。本地 Node HTTP 服务提供界面，Edge+CDP 做浏览器自动化，账密与 API Key 用 DPAPI 加密。仅支持 Windows 10/11 x64 且依赖 Microsoft Edge；部分题型未适配，遇卡题需手动处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客观题/主观题/附件题 AI 作答并自动提交，附件生成 Word 上传
- 图片识题与公式截图 OCR 识别，结果缓存
- 目标正确率五档滑块与 99% 档三次投票取多数
- 账密/API Key/Cookie 用 Windows DPAPI 加密，数据仅存程序目录

## 适用场景

- 批量完成学习通未完成的客观题作业
- 主观题/附件题由 AI 生成文档并自动上传
- 拍照/截图题目后自动识别并解答

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: > 一个绿色免安装的 Windows 桌面小工具：自动登录学习通、列出未完成作业，由 AI 辅助完成客观题、主观题和附件题，并自动提交。支持**图片识题**（拍照/截图直接识别），附件作业会自动生成 Word 文档并上传。
> L99: - **AI 引擎**：调用 DeepSeek Harness CLI（headless 模式）完成题目求解、主观题撰写、文档生成；使用私有 DSH_HOME 隔离，并关闭会话日志上传与遥测。
> L49: - **客观题（单选/多选/判断/填空）**：联网检索后自动填写并提交；大批量（如 252 题）自动分批求解。

## 星数曲线

```mermaid
xychart-beta
    title "3462974075-jpg/chaoxing-homework-assistant 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 16 --> 28
    line [17, 19, 23, 24, 26, 27]
```

2026-11-30 17 → 2026-12-07 27（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a1baa18749e1` · [字段定义](../../DATASET.md)*
