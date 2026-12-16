# Issue tracker: GitLab

本仓库的 Issue 和 Spec 托管在 GitLab Issues，统一使用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI 操作。

> 环境说明：当前 `GITLAB_TOKEN` 导出在 `~/.zshrc` 中；在非交互 `bash` 下若 `glab` 报 401，请通过 `zsh -ic 'glab ...'` 执行。

## 常用操作约定

- **创建 Issue**：`glab issue create --title "..." --description "..."`（多行正文用 heredoc；传 `--description -` 打开编辑器）。
- **读取 Issue**：`glab issue view <number> --comments`（机器可读输出加 `-F json`）。
- **列出 Issue**：`glab issue list -O json`，按需配合 `--label` 过滤。
- **发表评论（Note）**：`glab issue note <number> --message "..."`（GitLab 中评论称作 note）。
- **增删标签**：`glab issue update <number> --label "..."` / `--unlabel "..."`（多个标签可用逗号分隔或重复传参）。
- **关闭 Issue**：先用 `glab issue note <number> --message "..."` 写明关闭说明，再执行 `glab issue close <number>`（`close` 不接收评论参数）。
- **Merge Requests**：使用 `glab mr create`、`glab mr view`、`glab mr note` 等对应子命令。

在仓库目录内运行时，`glab` 会根据 `git remote -v` 自动推断目标项目。

## Merge requests as a triage surface

**MRs as a request surface: no.** _(如后续将外部 MR 纳入需求分诊队列，可改为 `yes`；`/triage` 读取该开关。)_

当设为 `yes` 时，MR 按与 Issue 相同的标签和状态流转：
- **读取 MR**：`glab mr view <number> --comments` 与 `glab mr diff <number>`。
- **列出待分诊外部 MR**：`glab mr list -O json`，过滤掉项目成员/维护者创建的 MR。
- **评论 / 标签 / 关闭**：`glab mr note`、`glab mr update --label`/`--unlabel`、`glab mr close`。

GitLab 的 Issue 和 MR 各自独立编号。

## When a skill says "publish to the issue tracker"

创建一条 GitLab Issue。

## When a skill says "fetch the relevant ticket"

执行 `glab issue view <number> --comments`。

## Wayfinding operations

供 `/wayfinder` 使用。**Map** 是一条带标签的 Issue，子工单为关联的 **child** Issues：

- **Map**：带 `wayfinder:map` 标签的单条 Issue（承载 Notes / Decisions-so-far / Fog）：`glab issue create --label wayfinder:map`。
- **Child ticket**：描述顶部写 `Part of #<map>`，关联到 map（`glab issue create --linked-issues <map> --link-type relates_to`），并打上 `wayfinder:<type>`（`research`/`prototype`/`grilling`/`task`）标签；认领后指派给执行者。
- **Blocking**：优先使用 GitLab 原生阻塞关系，通过评论发送快速指令 `/blocked_by #<n>`（`glab issue note <child> --message "/blocked_by #<blocker>"`）；免费版或不可用时退回在正文顶部写 `Blocked by: #<n>, #<n>`。所有阻塞项关闭即视为解除阻塞。
- **Frontier 查询**：用 `glab api projects/:id/issues/<map>/links` 列出 map 的子 Issue，保留带 `wayfinder:<type>` 标签且未关闭的项；排除存在未关闭阻塞项（原生 `blocked_by` 链接或 `Blocked by` 行）或已被指派的项，按 map 顺序取首个。
- **Claim**：`glab issue update <n> --assignee @me`（会话内首次写操作）。
- **Resolve**：`glab issue note <n> --message "<answer>"`，再 `glab issue close <n>`，并在 map 的 Decisions-so-far 追加上下文指针（摘要 + 链接）。
