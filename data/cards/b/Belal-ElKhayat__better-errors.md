# Belal-ElKhayat/better-errors

⭐ 3 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/Belal-ElKhayat/better-errors) · 个人维护

**命令行错误解释器：用 LLM 定位根因并经确认后修补代码**

包装或管道接收命令运行时的错误输出，解析 traceback 与失败处上下文，调用用户配置的 LLM API 生成通俗根因解释与代码补丁的 unified diff，显示 `Fix bug? [y/N]` 确认后才写盘，并保留时间戳备份支持一键撤销。发送前对 API key、凭证、JWT 等做脱敏；支持 PowerShell/cmd 钩子自动拦截常见开发命令；429/402 时自动暂停分析。需 Python 3.10+，源码安装，无 API 请求时可改用本地 ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捕获命令错误后生成根因解释与预览 diff，y/N 确认后才修改文件
- 发送 LLM 前脱敏 API key、凭证、数据库 URL、JWT 等敏感内容
- 时间戳备份与一键撤销（--undo）
- PowerShell/cmd 钩子自动拦截 python/pytest/go 等固定命令列表

## 适用场景

- 运行 Python/pytest 等命令报错时获得根因解释并自动修复
- 本地 ollama 后端实现零外部调用的错误分析
- 钩子安装后日常开发命令出错时自动触发分析

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: `better-errors` catches runtime errors from your commands, explains the **real root cause** instead of blindly repe
> L131: 4. **Analyze & Diff (`providers.py`, `patcher.py`):** Separates the plain-English root cause from the code patch, 

## 星数曲线

```mermaid
xychart-beta
    title "Belal-ElKhayat/better-errors 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `adcd55cfedac` · [字段定义](../../DATASET.md)*
