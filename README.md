# Project Memory Skill

`project-memory` 是一个帮助 AI 查阅和维护项目知识的 Skill。它让新会话能从项目本身找到设计理由、使用方依赖和经过验证的经验，判断这些依据在当前版本中是否仍然适用。

例如，发送端想省略值为 `null` 的字段来节省流量。接收端可能用 `null` 清空旧值，字段缺省时却保留旧值。这个 Skill 会引导 AI 在改动前核对接收逻辑和协议，并区分已观察到的行为与正式承诺。

[项目记忆设计方案](DESIGN.md) · [Skill 完整指令](skills/project-memory/SKILL.md)

## 安装到 Codex

**当前用户安装一次，各个项目可以共用。** 下面以 `$` 开头的示例都发给 Codex，无需在终端执行。

### 使用安装器

确保当前环境有权读取此仓库，然后向 Codex 发送以下请求。

```text
$skill-installer 请为当前用户全局安装 https://github.com/CainDez/project-memory-skill/tree/main/skills/project-memory
```

安装器默认将技能放入 `~/.codex/skills/project-memory`。若已设置 `CODEX_HOME`，安装位置为 `$CODEX_HOME/skills/project-memory`。

### 手动安装

已有仓库副本时，也可将 [skills/project-memory](skills/project-memory) 整个目录复制到当前用户的 `~/.agents/skills/` 下。Windows 对应 `%USERPROFILE%\.agents\skills`。请保留以下目录结构。

```text
project-memory/
├── SKILL.md
└── agents/
    └── openai.yaml
```

两种方式任选其一。安装后在 Codex 的技能列表中查找 `project-memory`。如果没有出现，重启 Codex 后再检查。详见 [Codex 技能安装说明](https://learn.chatgpt.com/docs/build-skills)。

## 为目标项目初始化入口

打开要接入的项目。需要先看改动时，可以只预览。

```text
$project-memory init 只预览拟议改动，不写文件。
```

要写入入口时，单独发送以下指令。

```text
$project-memory init
```

`init` 是本 Skill 对“初始化当前项目的记忆入口”的简写。它先读项目规则，仅在目标项目根目录的 `AGENTS.md` 中补充缺少的内容。文件不存在且确有需要时才创建。已有等效规则时保持原文，重复初始化无需追加。

入口说明何时查阅契约和使用方、何时调用技能核对和维护知识，以及哪些决定需要有权者确认。即使其他协作者没有安装技能，也能按入口中的规则工作。初始化不会创建记忆库、任务记录或 Git 提交。

## 日常使用

未初始化的项目也可以直接调用。日常查阅和审查不会触发初始化。需要明确使用本技能时，在请求中写出 `$project-memory`。

| 场景 | 发给 Codex 的示例 |
|---|---|
| 改动前查阅 | `$project-memory 计划把事件发送改为并行。查明哪些使用方依赖顺序，哪些行为已有契约保证。先不改代码。` |
| 复用旧经验 | `$project-memory 核对上次启动超时的排查结论是否仍适用于当前依赖版本，区分观察与根因。` |
| 随变更维护 | `$project-memory 根据本次变更更新受影响的接口说明，保留必要的设计理由，已有依据足够时不新增记录。` |
| 只读审查 | `$project-memory 审查本模块的项目记忆，列出容易漏查、互相矛盾或已经失效的依据，给出位置和最小修改建议。` |

具体知识随各自项目的代码、测试、注释和文档演进。查阅和审查默认只读。知识维护遵守任务授权，新增、变更或废止项目承诺需要有权者明确决定。

任务进度、阻塞和下一步由外部任务流程管理。续接工作时，工程中无法还原的上下文可由任务单、会话记录或用户说明补充。
