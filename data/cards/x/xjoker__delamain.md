# xjoker/delamain

⭐ 10 · Java · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/xjoker/delamain) · 个人维护 · 中文 README

**给 AI agent 提供 JADX 逆向能力的 headless MCP 服务器**

delamain 是一个 MCP 服务器，封装 JADX headless API，让 AI agent 对 Android APK/DEX/AAB 等输入执行反编译、代码搜索、交叉引用与数据流追踪、资源与 manifest 检查、Frida hook 生成、安全扫描及重命名标注。工具输出分页限幅以适配模型上下文窗口，索引落盘使内存在大型应用下保持有界；架构为 Python FastMCP 网关加 Java 后端，打包为单一 Docker 镜像，部署需设置 bearer token。项目处于早期开发阶段，接口可能发生破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 工具向 AI agent 暴露 JADX 反编译/搜索/图分析/安全扫描能力
- 工具输出分页限幅，图遍历带节点/深度预算与截断标记
- 带外文件上传，APK 字节不经模型上下文窗口
- 单一 Docker 镜像部署，堆上限自动取自容器 cgroup 限制

## 适用场景

- 让 AI 编码代理分析 APK 的反编译源码与调用图
- 在服务器/CI 等无显示环境批量运行 Android 逆向分析
- 为混淆应用生成 Frida hook 并做攻击面扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: **delamain** is an **MCP server** that exposes the full power of
> L31: delamain lets an AI agent *drive* JADX. Point it at an APK (or any other input
> L35: through **MCP tools designed for AI consumption**, not for a human clicking a


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8acc13a63a84` · [字段定义](../../DATASET.md)*
