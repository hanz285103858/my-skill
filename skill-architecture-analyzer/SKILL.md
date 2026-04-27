---
name: skill-architecture-analyzer
description: 分析 skill 的完整架构和源码，生成详细的中文分析文档。当用户想要分析某个 skill 的设计模式、架构、工作流、核心文件时使用。触发条件包括"分析skill"、"skill架构"、"skill解析"、"分析架构"、"解读skill"等。支持输入已安装的 skill 名称或文件夹路径。
user-invocable: true
argument-hint: "<skill-name 或 skill-文件夹路径> [--output <保存路径>]"
---

# Skill Architecture Analyzer

分析一个 skill 的完整架构，通过多个子 agent 协作生成详尽的中文分析文档。

## 输入解析

用户通过参数指定要分析的 skill 和输出路径：

**格式**: `<skill-name 或路径> [--output <保存路径>]`

**解析逻辑**:

1. 如果参数包含 `--output`，提取其后的路径作为保存路径，其余部分作为 skill 标识
2. 如果没有 `--output`，使用默认保存路径 `/home/hanz/docs/survey/<skill-name>解析/`
3. skill 标识可以是：
   - **已安装的 skill 名称**（如 `push`、`test-driven-debugger`）
   - **skill 文件夹的完整路径**（如 `/home/hanz/.claude/skills/push`）

## Skill 定位

根据用户的输入找到 skill 的实际位置：

### 方式一：按名称搜索

如果输入是一个名称（不包含 `/`），按以下顺序搜索：

1. `~/.claude/skills/<name>/` — 用户个人 skill
2. `~/.claude/plugins/cache/` 下递归搜索 `skills/<name>/` — 插件提供的 skill

使用 Bash 运行 `find` 搜索匹配的目录，取第一个匹配结果。

### 方式二：直接路径

如果输入包含 `/`，直接使用该路径。验证路径存在且包含 `SKILL.md`。

如果找不到 skill，告知用户并停止。

## 确定参数

找到 skill 后，确定以下参数：

- **skill_name**: skill 目录的名称（取路径最后一段）
- **skill_path**: skill 的根目录绝对路径
- **output_dir**: 文档保存目录（创建目录如果不存在）
  - 使用 `--output` 指定的路径，或默认路径
- **self_path**: 本 skill 自身的根目录路径
  - 即 `~/.claude/skills/skill-architecture-analyzer/`

## 三阶段分析工作流

```dot
digraph workflow {
    rankdir=TB;
    node [shape=box];

    "阶段一: 架构分析" [shape=box, style=filled, fillcolor="#E8F5E9"];
    "阶段二: 文件分析" [shape=box, style=filled, fillcolor="#E3F2FD"];
    "阶段三: 汇总" [shape=box, style=filled, fillcolor="#FFF3E0"];

    "阶段一: 架构分析" -> "阶段二: 文件分析";
    "阶段二: 文件分析" -> "阶段三: 汇总";

    "阶段一: 架构分析" -> "arch_agent" [label="派发", style=dashed];
    "arch_agent" -> "架构解析文档" [label="输出"];

    "架构解析文档" -> "阶段二: 文件分析" [label="提供核心文件清单"];

    "阶段二: 文件分析" -> "file_agents" [label="滑动窗口派发(≤1)", style=dashed];
    "file_agents" -> "文件解析文档们" [label="输出"];

    "阶段三: 汇总" -> "summarizer_agent" [label="派发", style=dashed];
    "summarizer_agent" -> "完整分析文档" [label="输出"];
}
```

### 调度管理策略

所有子 agent 通过 `run_in_background: true` 派发。主会话必须承担调度管理职责，不能被动等待。

**进度日志驱动的健康监控：**

每个子 agent 在每个分析步骤的开始和完成时，向 `log_path` 指定的日志文件追加一行进度信息（含时间戳和当前步骤描述）。主会话通过监控日志文件的活性来判断 agent 是否仍在正常工作。

**监控流程：**

1. 派发 agent 前，创建日志目录 `mkdir -p {output_dir}/.logs/`。
2. 每个 agent 的提示词中包含 `log_path` 参数（指向 `{output_dir}/.logs/{标识名}.log`）。
3. 派发 agent 后，立即用 Bash `run_in_background: true` 启动日志监控脚本，避免前台轮询占用交互。监控脚本通过 shell 循环检查日志最后修改时间（`stat -c %Y`），在日志停滞超过 180s 时输出停滞警告并退出。
4. **存活判定**：日志在最近 180s 内有更新 → agent 仍在正常工作，继续等待。
5. **停滞判定**：日志超过 180s 未更新 → 监控脚本输出停滞警告。
6. **停滞应对**：收到停滞通知后 `TaskStop` 终止 agent → 检查输出文件是否已生成 → 存在且非空则保留，不存在则跳过并记录警告。
7. 不设硬性总时长上限——只要日志持续更新，就让 agent 继续工作。
8. 最终报告中说明哪些 agent 停滞及恢复措施。

### 阶段一：架构分析

派发 **architecture-analyzer** agent，分析 skill 整体架构。

**Agent 配置：**
- 读取 agent 指令: `{self_path}/agents/architecture-analyzer.md`
- subagent_type: `general-purpose`

**传递参数：**
- `skill_path`: skill 根目录路径
- `skill_name`: skill 名称
- `output_path`: `{output_dir}/{skill_name}-架构解析.md`
- `format_ref_path`: `{self_path}/references/arch-file-ref.md`
- `log_path`: `{output_dir}/.logs/architecture.log`

**提示词模板：**

```
你是一个 skill 架构分析专家。请按照以下指令文件的要求完成分析任务。

**Agent 指令文件**: {self_path}/agents/architecture-analyzer.md

请先读取指令文件，然后按照其中的流程执行分析。

**参数：**
- skill_path: {skill_path}
- skill_name: {skill_name}
- output_path: {output_path}
- format_ref_path: {format_ref_path}
- log_path: {log_path}
```

**阶段一健康监控：** 派发后立即用 Bash `run_in_background: true` 启动日志监控脚本。监控脚本等待输出文件生成（`until [ -f {output_path} ]; do sleep 5; done`），生成后输出通知。若日志超过 180s 未更新且输出文件未生成，输出停滞警告。收到停滞通知后 `TaskStop` 终止 agent 并检查输出文件。

**阶段一完成后：**
1. 读取生成的架构解析文档
2. 从"核心文件清单"章节中提取所有标记为"必须解析"和"建议解析"的文件路径
3. 如果没有找到核心文件清单，默认将 SKILL.md 和 agents/*.md 列为核心文件

### 阶段二：文件分析（滑动窗口并行）

对每个核心文件派发 **single-file-analyzer** agent。采用滑动窗口策略，**最多同时运行1个 agent**。

**滑动窗口流程：**

1. 将所有核心文件放入待处理队列。
2. 从队列中取出第1个文件，为其派发一个 agent（`run_in_background: true`），记录 agent 的 task_id。
3. 用 Bash `run_in_background: true` 启动日志监控脚本，等待该 agent 的输出文件生成或日志停滞。当 agent 完成时（收到完成通知或监控脚本报告输出文件已生成），立即从队列中取出下一个文件派发新 agent。
4. 若监控脚本报告日志停滞超过 180s：`TaskStop` 终止 agent → 检查输出文件是否存在。存在则保留，不存在则标记为"跳过"。然后继续队列中下一个文件。
5. 重复直到队列清空且当前 agent 已返回。

**Agent 配置：**
- 读取 agent 指令: `{self_path}/agents/single-file-analyzer.md`
- subagent_type: `general-purpose`

**对每个核心文件，传递参数：**
- `file_path`: 核心文件的完整路径
- `skill_name`: skill 名称
- `output_path`: `{output_dir}/{skill_name}-{文件名（不含扩展名）}详细解析.md`
- `skill_context`: 从架构解析文档中提取的 skill 概述（2-3 句话）
- `format_ref_path`: `{self_path}/references/core-file-ref.md`
- `log_path`: `{output_dir}/.logs/{文件名（不含扩展名）}.log`

**提示词模板（每个文件一个 agent）：**

```
你是一个 skill 文件分析专家。请按照以下指令文件的要求完成分析任务。

**Agent 指令文件**: {self_path}/agents/single-file-analyzer.md

请先读取指令文件，然后按照其中的流程执行分析。

**参数：**
- file_path: {file_path}
- skill_name: {skill_name}
- output_path: {output_path}
- skill_context: {skill_context}
- format_ref_path: {format_ref_path}
- log_path: {log_path}
```

**重要约束：** 每次只派发1个 agent，完成后再派发下一个。这样能有效避免 API 速率限制。

### 阶段三：汇总

所有文件分析完成后，派发 **summarizer** agent，汇总为最终文档。

**阶段三健康监控：** 派发后立即用 Bash `run_in_background: true` 启动日志监控脚本，等待最终文档生成。若日志超过 180s 未更新且最终文档未生成，输出停滞警告。收到停滞通知后 `TaskStop` 终止 agent → 检查最终文档是否已生成。若存在则使用；若不存在则主会话自行汇总（读取已有文档内联生成）。

**Agent 配置：**
- 读取 agent 指令: `{self_path}/agents/summarizer.md`
- subagent_type: `general-purpose`

**传递参数：**
- `arch_doc_path`: `{output_dir}/{skill_name}-架构解析.md`
- `file_docs`: 所有文件解析文档路径的 JSON 数组字符串
- `output_path`: `{output_dir}/{skill_name}-完整分析文档.md`
- `skill_name`: skill 名称
- `format_ref_path`: `{self_path}/references/final-file-ref.md`
- `log_path`: `{output_dir}/.logs/summarizer.log`

**提示词模板：**

```
你是一个技术文档汇总专家。请按照以下指令文件的要求完成汇总任务。

**Agent 指令文件**: {self_path}/agents/summarizer.md

请先读取指令文件，然后按照其中的流程执行汇总。

**参数：**
- arch_doc_path: {arch_doc_path}
- file_docs: {file_docs}
- output_path: {output_path}
- skill_name: {skill_name}
- format_ref_path: {format_ref_path}
- log_path: {log_path}
```

## 输出文件

分析完成后，在 `output_dir` 下生成以下文件：

| 文件 | 说明 |
|---|---|
| `{skill_name}-架构解析.md` | 整体架构分析，包含目录结构、设计模式、工作流 |
| `{skill_name}-<文件名>详细解析.md` | 各核心文件的深入解读（每个核心文件一个） |
| `{skill-name}-完整分析文档.md` | 最终汇总文档，包含所有分析内容 |

## 向用户报告

全部完成后，向用户报告：

```
分析完成！已生成以下文档：

1. 架构解析: {output_dir}/{skill_name}-架构解析.md
2. 文件解析: {列出各文件解析文档}
3. 完整分析: {output_dir}/{skill_name}-完整分析文档.md

所有文档均使用中文撰写。
```

如果有 agent 停滞或文件被跳过，在报告中追加说明：

```
注意：以下文件因 agent 停滞被跳过：{列出跳过的文件名}。
已生成的文档仍可使用，但可能不完整。
```
