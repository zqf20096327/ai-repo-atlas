# trustabl/trustabl-vscode

⭐ 27 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/trustabl/trustabl-vscode) · 组织维护

**在 VS Code/Cursor 中扫描 agent 代码可靠性问题的诊断插件**

该扩展在保存相关文件时运行 trustabl agent-reliability 扫描器，把结果以原生诊断（Problems 面板）、侧边栏视图（Findings/Scores/Dependencies/Vulnerabilities）和详情 webview 呈现。扩展本身不内置扫描器，而是调用 trustabl CLI 并解析其 JSON 输出；CLI 二进制按设置路径、PATH、GitHub Releases 下载（带 sha256 校验）的顺序解析。Dependencies 视图按生态分组列出声明依赖，Vulnerabilities 视图通过 OSV 数据库匹配 CVE。面向使用 agent 框架开发的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保存/打开工作区时自动运行 trustabl scan 并渲染为原生诊断
- 检测器类别覆盖 claude_sdk、openai_sdk、google_adk、mcp、langchain、crewai、autogen 等 9 类
- Dependencies 视图按生态分组的依赖清单 + OSV 数据库 CVE 匹配
- CLI 二进制自动解析/下载并以 checksums.txt (sha256) 校验

## 适用场景

- 在 IDE 中边写 agent 代码边获得可靠性问题的实时诊断
- 审计项目对 agent 框架依赖的清单与已知漏洞
- 按检测器类别或严重级别过滤扫描结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Runs the Trustabl
> L95:  (`claude_sdk`, `openai_sdk`, `google_adk`, `mcp`, `langchain`, `crewai`,

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/trustabl-vscode 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-26 27 → 2026-12-25 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `13476837fbca` · [字段定义](../../DATASET.md)*
