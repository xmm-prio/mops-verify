# Issue tracker：GitHub

本仓库的 issue 与 spec 以 GitHub Issues 形式存放。所有操作使用 `gh` CLI。

> 注意：工作目录需要是已关联 GitHub remote 的 git 仓库，`gh` 才能推断仓库信息。

## 常用操作

- **创建 issue**：`gh issue create --title "..." --body "..."`。多行内容使用 heredoc。
- **查看 issue**：`gh issue view <number> --json number,title,body,labels,comments`。
- **列出 issue**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，按需附加 `--label` 与 `--state` 过滤。
- **设置父子关系**：`gh issue create --parent <parent> ...`，或事后执行 `gh issue edit <parent> --add-sub-issue <child>`（需要 `gh` 2.94+）。旧版本可使用 `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`。若不使用 sub-issues，则在子 issue 正文顶部写入 `Part of #<parent>`。
- **评论 issue**：`gh issue comment <number> --body "..."`。
- **添加 / 移除标签**：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`。
- **关闭 issue**：`gh issue close <number> --comment "..."`。

## 把 PR 作为请求入口

**当前设置：否。** _（若希望外部 PR 也作为功能请求进入 triage，改为 `yes`；`/triage` 会读取此开关。）_

设置为 `yes` 后，PR 与 issue 使用相同的标签与状态，对应的 `gh pr` 命令如下：

- **查看 PR**：`gh pr view <number> --comments`，diff 使用 `gh pr diff <number>`。
- **列出待 triage 的外部 PR**：`gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
- **评论 / 打标签 / 关闭**：`gh pr comment`、`gh pr edit --add-label` / `--remove-label`、`gh pr close`。

GitHub 的 issue 与 PR 共用同一编号空间，因此裸 `#42` 可能指向二者之一：先用 `gh pr view 42` 查询，失败则回退到 `gh issue view 42`。

## 当 skill 要求“发布到 issue tracker”

创建一个 GitHub issue。

## 当 skill 要求“获取相关 ticket”

按上文 **查看 issue** 的方式读取。

## 导航（Wayfinding）操作

由 `/wayfinder` 使用。**map** 是一个 issue，**child** 是挂在 map 下的 issue。

- **Map**：带有 `wayfinder:map` 标签的单个 issue，正文包含 Notes / Decisions-so-far / Fog 三部分。创建命令：`gh issue create --label wayfinder:map`。
- **Child ticket**：作为 GitHub sub-issue 挂在 map 下的 issue（参见上文 **设置父子关系**）。若未启用 sub-issues，则在 map 正文的任务列表中添加该子 issue，并在子 issue 顶部写入 `Part of #<map>`。标签为 `wayfinder:<type>`（`research` / `prototype` / `grilling` / `task`）。认领后，ticket 指派给驱动该工作的开发者。
- **阻塞关系（Blocking）**：使用 GitHub 原生的 **issue dependencies**，这是最规范且在 UI 中可见的表示方式。添加依赖边：`gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`，其中 `<blocker-db-id>` 是阻塞方的数字 **database id**（通过 `gh api repos/<owner>/<repo>/issues/<n> --jq .id` 获取，而非 `#number` 或 `node_id`）。GitHub 会返回 `issue_dependencies_summary.blocked_by`（仅统计未关闭的阻塞项，即实时门禁）。若不可用，则在子 issue 正文顶部写入 `Blocked by: #<n>, #<n>`。所有阻塞项关闭后，ticket 才算解除阻塞。
- **前沿查询（Frontier query）**：列出 map 下未关闭的子 issue（`gh issue list --state open`，限定于 map 的 sub-issues / 任务列表），剔除存在未关闭阻塞项（`issue_dependencies_summary.blocked_by > 0`，或 `Blocked by` 行中有未关闭的 issue）或已有指派人的项，按 map 中的顺序取第一个。
- **认领（Claim）**：`gh issue edit <n> --add-assignee @me`，这是会话中的第一次写操作。
- **解决（Resolve）**：`gh issue comment <n> --body "<answer>"`，然后 `gh issue close <n>`，最后在 map 的 Decisions-so-far 中追加一条上下文指向（摘要 + 链接）。
