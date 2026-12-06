# rasros/lx

⭐ 54 · Go · MIT · 推送 2026-11-03 · [GitHub](https://github.com/rasros/lx) · 个人维护

**面向开发者的 CLI：把项目文件打包成可粘贴的 LLM 上下文**

用 Go 编写的命令行工具：指向一个目录后遍历文件树，遵守 .gitignore 等忽略规则、跳过二进制文件，将文件内容打包为 Markdown/XML/HTML/纯文本输出并附带 token 估算。支持 glob 包含/排除、每文件行数截断、签名提取（-u）、剪贴板复制、stdin 管道组合、远程仓库 URL 抓取（GitHub/GitLab/Bitbucket/Codeberg）、压缩包与 PDF/Office/音视频元数据展开、分段流式处理，以及通过 SKILL.md 供编码 agent 调用。安装方式为 go install 或 shell 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 目录打包为 Markdown/XML/HTML/纯文本并给出 token 估算
- 支持远程仓库 URL 抓取未 clone 的项目
- -Z/-D/-M 标志可展开压缩包、抽取 PDF/Office 文本、读取音视频元数据
- 提供 coding-agent skill（SKILL.md）供 Claude/OpenCode 等使用

## 适用场景

- 把代码库上下文粘贴给 LLM 做解释或审查
- 将本地改动（git diff 文件列表）打包发送给 LLM
- 让编码 agent 在探索代码库时调用 lx 收集上下文

## 场景标签

 · 领域:开发者工具/LLM 上下文准备

## 证据(README 行号)

> L6: lx turns a pile of files into one prompt you can paste into an LLM.
> L43: Attach a prompt with -p and pipe it into a tool like llm:

## 星数曲线

```mermaid
xychart-beta
    title "rasros/lx 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-02", "2026-12-06"]
    y-axis "stars" 53 --> 56
    line [54, 55, 54, 54]
```

2026-11-06 54 → 2026-12-06 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c9db07465a1e` · [字段定义](../../DATASET.md)*
