# Changelog

All notable changes to Crosscheck are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.11.1 - 2026-12-25

### Changed

- Update the libraries that Crosscheck uses. This version adds no features and changes no workflows.

## 1.11.0 - 2026-12-23

### Added

- See which decision models fit your server in **Settings > Local models**, with the size, the license, and an install command to copy for each one. The page also explains what a second opinion can and cannot tell you.
- Keep the **Second opinion** of a finding after a restart. The inbox row shows it, such as **2nd opinion · 92% real**, and you can open other findings while the model works.
- See in each batch item which skills and MCP servers of the preset it left out, and why.

### Changed

- Open Crosscheck only once for the same data. A second copy says **Crosscheck is already open** and closes, so it no longer runs the same reviews and batches again.
- Check the exact preparation and check commands of each pull request and folder before you start a batch, with the pull request author next to them. A review runs only the command lines that you saw when you approved them.
- Take the skills and MCP servers of the preset groups into a batch, as a single review does.
- Let an external AI client draft a reply to a review thread with `run_comment_action` and its `threadId`. `run_finding_action` no longer offers `reply`.

### Fixed

- Continue a paused batch after a restart with **Resume**, **Retry failed**, or **Requeue**. **Retry failed** keeps the batch paused. Batches that you paused in an earlier version cannot continue, so start them again.
- Stop all the work of a review when you select **Stop**, including its preparation command, and keep a deleted review from coming back.
- Keep the proof steps, the ticket links, and the first review of each engine when an adversarial review continues after a restart or when you retry one engine.
- Find matches for a watch with no repository, and keep apart two pull requests with the same number in different repositories.
- Read the history of repositories that show commit signatures, and count changes in files with accents in their names.
- Say that an account has no access to a repository instead of showing a general error. A related ticket that you cannot read no longer stops the others from loading.
- Return to the exact reading place in **All files**, and scroll to the file that you select.
- Stop repeated reloads when the repository list, the review list, or the detection of the AI CLIs fails. Each one now shows **Try again**.
- Show no finding count when a report does not load, instead of **0 findings**.
- Check on Linux that the AppImage folder allows writing before an update downloads.
- Open more tooltips with the keyboard, including cut titles and paths. Filters that do not apply to local pull requests are now off and say why.

### Security

- Keep the MCP server configuration of an Antigravity CLI session, which can hold tokens, out of reach of the other AI engines that review the same pull request.
- Delete the temporary configuration files of AI sessions, which can hold tokens, when a session stops, fails to start, or is left behind by a crash.
- Keep pull request text, terminal output, and model answers out of the app log.

## 1.10.0 - 2026-12-22

### Added

- Ask a decision model on your computer for a **Second opinion** on an AI finding. Turn it on in **Settings > Local models** and choose Ollama, LM Studio, or llama.cpp. The finding then shows how likely it is to be real, as advice that changes no score and posts nothing. The connections to LM Studio and llama.cpp follow their documentation and are not tested on a real server. The suggested model, `nimble-v3`, allows noncommercial use only.

### Fixed

- Stop the review from reloading without end when the report of a finished AI review does not load. The error now shows **Try again** in **Review** and in the findings of a stack.
- Show the error message and the exit status of an AI CLI that stops right after it starts, which could get lost on Linux.

## 1.9.1 - 2026-12-21

### Fixed

- Wrap tab rows across **Review**, the side panel, briefings, and **Settings** when the window is narrow so every tab stays visible without sideways scrolling.

## 1.9.0 - 2026-12-19

### Added

- Sign in to document servers with Antigravity CLI from **Settings > Tickets**. Choose **Sign in** for your provider and finish in the CLI’s `/mcp` menu.

### Changed

- Start a review even when the diff may exceed the AI model’s context window. Review and batch setup now warn you and let you continue or select fewer files.
- Hover over more icon buttons or focus them with the keyboard to see what they do, including how to delete a preset or remove an engine from a comparison.

### Fixed

- Show which GitHub thread filters are active in **AI Hub > Context**.
- Recognize an existing Codex OAuth sign-in and keep using it when another configuration lists the same document server under a different name.
- Save a **Revisit** note in one step and flag oversized notes in the pull request details before saving.

## 1.8.1 - 2026-12-16

### Changed

- Require confirmation before deleting a batch from the toolbar in **Batches**: clicking the delete button opens a dialog that names the batch and confirms that individual review runs and comments on GitHub stay.
- Replace the hollow square icon on stop buttons across **Batches**, **AI Hub**, **Review**, preparation rows, and **Worktrees** with a circle-stop icon so stop controls do not look like checkboxes.

## 1.8.0 - 2026-12-16

### Added

- Control a running batch from its toolbar and queue in **Batches**: collapse the **Batch runs** sidebar to a narrow rail or drag to resize it, use **Pause after active** to let running reviews finish before pausing, open the **Stop** menu for **Stop after active** or **Stop now**, and exclude a queued item, stop an active item, or include or retry a skipped, failed, or cancelled item from its row.
- See the head commit status in the pull request header: the current head SHA (or `worktree -> head` when new commits exist), a **Latest** or **New commits** badge, the time of the last check, and a **Check** or **Update to latest** button to fetch new commits and update the worktree.
- Let an external AI client run AI actions and threads through the control MCP server with the new **AI actions and threads** permission group in **Settings > External AI control**. Clients can run finding, comment, and diff-line actions, start and continue PR chats, and generate briefings, review plans, and quizzes, with every result saved in the PR threads and history of the app.
- Expand the control MCP server to 64 tools across six permission groups: read reviewed PRs, diffs, pinned files, finding threads, chats, briefings, batches, learned rules, and local folders; manage learned rules; pause, resume, exclude, requeue, or retry batch items; mark a PR as reviewed; and delete finished review runs.

### Changed

- Replace the direct **Rerun on the new commit** and **Rerun on the selection** buttons with a warning banner (**New commit since the last review** or **Selection changed since the last review**) that shows the reviewed and current commits so you can adjust the configuration before starting a new review.

## 1.7.0 - 2026-12-15

### Added

- A review that ends with no findings on a clean pass shows a **No findings** panel in the inbox with **Approve this PR**. The button opens the post dialog with Approve selected, and nothing posts before you click. A failed engine, a failed check, a review of an older commit, or your own PR shows the reason instead.
- The **Context** preview and the staged and unstaged files of a local folder show the files as a folder tree. A folder checkbox keeps or leaves out every file under it, and **All**, **Inverse**, and **None** act on the files that the filter shows.
- The review setup shows a notice for a ticket with 10 or more items, with the counts of tickets, links, and documents and their share of the size estimate. It names the related repositories that the next plan searches, and the run summary lists them and marks a plan of an older commit.

### Changed

- The approval of the project sources of a repository moves out of the skills picker into a warning banner at the top of the review setup, with an **Approve** button. The banner names every skill, MCP server, settings file, and instructions file that it approves. The batch start dialog shows the same banner for each repository and folder that waits.
- A batch uses the screens of the single review: the setup shows the context choice, a size estimate, and the start blockers of each target, and each item shows the stages, the engine activity, and the inbox, with filter, dismiss, draft, and open in the diff. The batch post shows the review event, the drafts, and the **Already on GitHub** check for each PR, and posts only when you click.

## 1.6.0 - 2026-12-15

### Added

- An external AI client that sends a progress token gets a progress notification every 15 seconds while a control call waits for your answer in the ask dialog or the post dialog, so the client does not time out.
- **Configuration of this run** in the report shows the reviewed commit, the thread filters, and the repository instruction files that the run read, in the **Setup**, **Context**, and **Preparation** groups.

### Changed

- An engine pick in one AI action or chat of a review becomes the default of every place of the same kind in that pull request or folder, and it stays after a restart. Research actions, such as the chat and Verify, share one pick, and simple tasks share another. Set the engine of a pull request with no pick in **AI actions engine for new PRs** in **Settings**.
- The **Context** section of the review setup leaves out bot threads by default with **No bots**, and the thread list has **All**, **None**, and **Invert**.
- **Copy fix prompt** shows a status line next to the review actions that names the copied comments and files, or the copy error.
- A review start checks its blockers once, so the start of a local folder review takes one snapshot instead of up to three.

### Fixed

- The **External AI control** section of **Settings** loads again. It stayed at **Reading the control settings…**, so you could not turn on the control, choose the permission groups, or add a client.
- The chat shows the busy card of the engine while it answers a starter question of the overview, such as **What are the riskiest changes?**, or a question of the briefing. When the question fails, the chat shows the failure with **Retry**.
- The **Repository instructions** row shows the instruction files after the worktree opens, and shows the error of a failed read.
- A symbolic link at `AGENTS.md`, `CLAUDE.md`, or `REVIEW.md` reads the file that it points to in the base commit of the pull request.
- The length limits of the Revisit note, the watch name, the control client name, and the label filter count the same way in the form and in the app. A text with emoji that the form accepts no longer fails when you save it, and the messages say that some emoji count as two.

### Security

- An error of an External AI control tool, and the scan error of a new scan root, show `<path>` in place of each local path.
- A kept side or a resumed AI session runs only in the folder of its account and pull request. A run from the old folder layout is refused, OpenCode refuses a link that points outside the pull request folder, and a read of Antigravity CLI outside its workspace shows as a question that needs your answer.

## 1.5.0 - 2026-12-12

### Added

- Let an external AI drive Crosscheck through the control MCP server, started with `crosscheck mcp --control`. Turn on each permission group in the **External AI control** section of **Settings**, and ask to confirm each call. Each client gets its own token, and an audit log records each call. The tools find repositories and pull requests, read and change the settings, run reviews and batches, manage watches, Revisit notes, triage, and drafts, and open the post dialog. Only the **Post** button of the dialog posts a review.
- Merge a stack from the stack rail with the new **Merge** button. The dialog shows the merge plan and asks for confirmation. The rail lists the saved merge records, and you can dismiss a record with the **Unknown** state.
- The review setup opens with a **Context** section that lists each source that the review reads: the diff and the PR text, the GitHub threads, the ticket, the skills, the MCP servers, the repository instructions, and the preparation results. **What the review sends** sums the sizes and the engine runs, with **Preview prompts…**.
- The PR review reads the GitHub review threads and the PR conversation. You can leave out threads and messages, or filter them, in the review setup.
- A finding that is already on GitHub shows as **Already on GitHub**, and Crosscheck never posts it twice.
- A run warns when the preparation or check commands change tracked files of the worktree.

### Changed

- Each AI answer uses only the given material and cites it. The briefing, the review plan, the context pack, the ticket brief, and the answers show their citations as **Sources**, and show **Not enough information** when the material is not enough.
- The evidence of each finding must quote the code of the head commit. A finding whose evidence is outside its lines is marked.
- The **Review plan** tab opens on a toolbar and the steps. The current step is open, and the other steps fold.

### Fixed

- A review run keeps the context that you chose. A new run reuses an earlier run or an agent session only with the same ticket and related repositories.
- A missing pull request shows **This item does not exist**, instead of a missing access to the repository.
- The post dialog shows the comments outside the diff.
- Process starts and tmux commands stay stable under load on macOS, and the MCP connector check no longer fails after the Claude Code CLI updates itself.

## 1.4.1 - 2026-12-10

### Changed

- The code of the app is split into smaller functions with tests, and the behavior stays the same. Each frontend function has a complexity of 10 or less, and the duplicated code dropped from 37 copies to 21.
- The Rust crates have more tests. The orchestration commands of the app run in tests with a real tmux runner and a fake Claude Code, and mutation testing checks the changed code: 163 mutants caught and 4 left.

### Fixed

- A review of a local folder that is a linked worktree, made with `git worktree add`, no longer stops at **Claude Code needs your answer first.** when you trust its main checkout. Claude Code reads the trust of a linked worktree from its main checkout, and Crosscheck now does the same.
- A batch that you delete stays deleted when its last review saves at the same time.
- **Clone** refuses a repository that is bound to a local clone already, instead of a second clone.
- The ticket keys of a pull request include the keys in the commit messages of its bound clone.

## 1.4.0 - 2026-12-10

### Added

- Run the check commands of a repository before each review. Add them in **Check commands** of the repository settings, such as `pnpm test` with a display name. **Start review** asks you to approve them for each head commit, and the **Check results** section of the report shows each result with its output. A failed check or a timeout does not stop the review.
- Check each requirement of the linked ticket in the new **Checklist** tab of the review side panel. Each row shows the AI coverage, such as **Covered** or **Missing**, with links to the evidence in the diff, and a check mark that you set and that stays after a restart. Set **Acceptance criteria field** in **Settings > Tickets** to read the requirements from a Jira field. Without it, the checklist uses the ticket brief.
- Open **File overlap matrix…** from the menu of the stack rail to see which files the pull requests of a stack share. Select a cell to open the file in that pull request.

### Changed

- The **Statistics** view has charts and filters. Filter by time range, repository, engine, and model, or select a bar of the **Engines** or **Modes** chart to filter by it. The filters stay in the URL, and **Reset filters** clears them. The **Acceptance** tab is now **Overview**, and the **Learned rules** tab shows the count of candidate rules.
- The **Since last review** scope shows only the changes of the pull request after a rebase or a force push, without the changes of the base branch.
- Bars show proportions in more places: the kept and excluded size of **Preview context**, the consensus of an adversarial run in the report header, the progress and severity of a batch, the read progress of each stack layer, the file roles of a diff in the review overview, and the disk usage of the worktrees by status. A finding of an adversarial run shows the range of the confidence of its engines.

### Fixed

- An action that started under one GitHub account, such as a cancel, a stop, or a change to a learned rule, no longer changes the data of another account after you switch accounts.
- An engine card keeps its fields when you remove another engine card.
- The hint of the confirmed findings names **Add as draft…** and **Post review**, and the ticket checklist points to the **Brief** tab.

### Security

- Read `AGENTS.md`, `CLAUDE.md`, and `REVIEW.md` from the base commit of a pull request, so a pull request cannot change the rules of its own review. **Preview context** shows the file and the commit of each one, and the review waits until you approve each file.

## 1.3.0 - 2026-12-07

### Added

- Open **Statistics** from the rail or the command palette to see how many AI findings you posted or dismissed. The **Acceptance** tab has one row for each repository, mode, and engine, with the reasons of each dismissal, and the **Repository** filter applies to both tabs.
- Teach a review rule to a repository: on a finding that you dismissed as **Wrong** or **Not worth it**, choose **Propose a rule**. The AI writes a candidate rule, which you edit and approve in the **Learned rules** tab of **Statistics**. Each active rule goes into the next reviews of its repository. You can disable, enable, or delete a rule there.
- Filter the findings of the inbox by lowest severity and, for an adversarial run, by verdict list. The filter stays after a restart, shows how many findings it hides, and **Show all** clears it.
- Press `v` in the file tree to mark the selected file as reviewed or not reviewed. Press `Shift+V` to mark it and go to the next file that is not reviewed.
- Save the findings of a finished run as a JSON file with **Export JSON** on the run line of the inbox. The file holds the pull request, the head commit, the engines, and each finding with its list, score, and triage.
- See pull requests that you reviewed and whose author pushed new commits since in the new first lane of the queue, **Returned to you**.
- See an **Agent** badge on a pull request that a coding agent opened, whose last commit has an AI co-author, or whose label marks it as written by AI. The badge shows in the PR header and on queue cards, and its tooltip gives the reason.
- See a risk marker on the files of the file tree and of the review plan that touch authentication, cryptography, a database migration, a CI workflow, or a dependency manifest, that other people own in CODEOWNERS, that change a public API with no test change, or that changed in 10 or more commits in the last 90 days. The tooltip of the file gives each reason.
- See the size of a review before you start it: the files, the changed lines, the tokens of the diff, and the engine runs.

### Changed

- Each queue card shows your last review of the pull request, such as **You approved, new commits since**, and the size of the change.
- Refuse a review of a diff with more than 300 files or 20,000 changed lines. Leave files out in **Preview context**, or review a smaller part.

### Security

- Remove HTML comments and invisible characters, such as zero-width and bidirectional control characters, from pull request and ticket text before it reaches an AI engine, because a reader on GitHub or Jira does not see them. **Preview context** shows how many it removed.
- Update `serde_json` to fix the advisories RUSTSEC-2026-0649 and RUSTSEC-2026-0650.

## 1.2.2 - 2026-12-04

### Fixed

- Write each call of an AI engine to the call log of the review before the next step reads it, so a review no longer misses a call that the engine made. The reproduction test of a critique and a saved Jira token are written in full before they are used.

## 1.2.1 - 2026-12-04

### Added

- Score each AI finding from 1 to 100 for how sure each engine is that the issue is real: in its review, in its critique, and in its rebuttal. The finding shows the score of each engine and a final score, and each consensus list puts the highest final score first. The **Scores** row of a report shows the mean score of each engine at each step.
- Start a new review from the configuration of a previous review with **Copy configuration** in **Previous reviews**.

### Fixed

- Apply the extra instructions of a review to each finding, also when the engine retries after a missing skill. A review reuses earlier findings only when their extra instructions match.

## 1.2.0 - 2026-12-04

### Added

- Mark an AI finding in the inbox of the **Review** tab with **Commented by others** and a thread count when other people already commented on its lines.
- Let the adversarial critic prove a finding with a reproduction test, which Crosscheck runs on the head of the pull request.
- List the running AI requests of each open review in the sidebar, with a link to each session.
- Remember the last location, filters, selection, and scroll of each section for the app session.
- Open a pull request from the list with one click on its state icon, its number, or its title.
- Go back from the terminal of **Worktrees** to the view that opened it.
- Check the document servers and the MCP servers on **Tools & connections**. The checks cover only the servers that Crosscheck uses: its own server, the document server of each ticket connector, and the servers of the skill groups and the review presets.
- Check that Claude Code trusts the worktree clone before each AI action. The sign-in status of each CLI shows apart from its detail.

### Changed

- Show **Generate** of the briefing and of the review plan next to the engine picker. **Stop** takes its place while it runs.
- Classify claude.ai/code/artifact links as Claude artifacts.

### Fixed

- Check the Claude Code trust of the clone itself. A trusted folder above a clone no longer passes the check, so a session no longer asks again.

## 1.1.0 - 2026-12-03

### Added

- Keep Crosscheck in the system tray, with the pull requests that wait for you and the review activity. Closing the window hides it.
- Choose up to three engines for simple tasks in **Settings**. Reply drafts, rewrites, and the draft chat start on the first one whose CLI is ready. Every engine picker shows the shortcuts **A**, **B**, and **S1** to **S3**.
- Open **About Crosscheck** for the version, the platform, the data folder, and links to the website, the release notes, and the issue form. Open **Settings…** from the app menu with Cmd+, or Ctrl+,.
- Run health checks from **Tools & connections**: git, gh, tmux, the GitHub and Jira sign-ins, the sign-in and the trust question of each AI CLI, and a Codex sandbox self test that spends no tokens. The first review of an app session runs them once and warns about a failed check.
- See one card for each engine that fails, with the last lines of its CLI. **Copy report** copies the app, the CLI, the model, the stage, the exit status, and the output, with the credentials masked.
- Check the Jira and Notion tokens when you save them, and again with **Check token**. Each document provider shows the sign-in state of each CLI.
- Add the **Tickets** and **Check the setup** steps to the setup wizard.
- Ask the AI about the review body in **Post review**. **Summarize the changes**, **Write an approval**, **Shorten**, and **Expand with reasons** answer as a thread, with the actions of a thread answer. **Use this answer** replaces the body, and you can undo it. Select answers, then **Add to the body** or **Combine into the body**.
- Mark the files with your own comments in the file tree.
- Move the drafts of an earlier commit to the new head after a push, with an **Outdated** badge. Each AI answer of such a draft names the commit that it read.
- List the running review first in **Previous reviews**, with a **Running** badge, and go back to its live output.
- Resize the columns of the PR explorer with a drag or the arrow keys, and collapse its details panel to a rail. A double click resets a column.
- Resize the repository list column of **Repositories**.
- Mark the open reviews that have no activity, and close them in one step.
- Add **Save and leave** to the dialog of unsaved settings.
- Show the model and the effort of an engine badge in its tooltip.
- Show a busy card for each engine that answers in a chat.
- Show the running sources, the selection tools, and **Show in diff** in **Add as draft**.
- Explain the AI note, and preview it under each included comment.

### Changed

- Show **Tools & connections** as one row for each program, account, folder, and AI CLI, in groups, with a health column, one **Check all** button, and a summary of the problems. The health checks run only when you select **Check all**. The setup gate and the setup wizard use the same rows.
- Name a preset in **Configuration of this run** only when the run used it unchanged. An edited preset reads "None. Started from …, edited", and a dispute with the adversary names the disputed run.
- Keep your manual comments across review runs. An excluded draft stays visible, but no draft count includes it.
- Show the previews of thread comments as Markdown.
- Show only the stages that the type of the review runs. A stage that the run skipped shows as skipped.
- Mark the **Pinned** and **All repositories** headers of **Repositories** more strongly.
- Keep the sidebar menus in view, and scroll only the open reviews. **Local folders** stays in view.
- Close the scan result of a projects folder after a few seconds.
- Leave the settings of local folders out of a configuration export.
- Show the pointer cursor on every element that you can click.

### Fixed

- Start Codex in its file system sandbox when its binary is a symbolic link.
- Leave the Claude Code footer of a pull request body out of its links.

## 1.0.0 - 2026-12-02

### Added

- Ask about each comment and each AI answer from its own footer, with **Ask** and the engine picker. The question box opens under the message it names, and Escape, **Cancel**, or a sent question closes it.
- Fold the replies of an AI answer with a click on the line at their left. The folded line shows their count and engines, such as "2 replies · Claude, Codex".
- Show the first reply under an AI answer, and the others with **View N more replies**. A running reply always shows.
- Show one AI answer and its replies with **Focus this branch**, under a path back to the whole thread.
- See a running AI answer at a glance: it shows **Answering**, the time since it started, and a moving line on its top edge.
- Undo **Remove answer**. The notice names the answer and its replies, and **Delete** removes them now. The removal is final after 8 seconds, and the count waits while the pointer or the keyboard focus is on the notice.
- Run the Write actions on every AI answer, also on a Verify or Challenge answer with no proposed text.
- List every conversation of a finding in **Add as draft**: the initial reviews, the critique, and the rebuttal of the debate, the refine chats, the rewrites, and the answer of each Verify and Challenge.
- See which AI action runs on each thread of the review, such as "Running · Verify the finding", in the inbox and in the diff.
- Keep the verdict of a dismissed finding, such as Confirmed, next to the reason of the dismissal.
- Link the ticket, the requirement, or the document that an AI text rests on, so the reader of a posted comment can check the source.
- Choose the tickets and links to include in the context of the briefing and the review, with **Select all** and **Unselect all**. The **Ticket** tab and the review setup share one choice for each pull request.
- Check for updates at startup and then every hour.

### Changed

- Write a merged comment as one finding: the point, the reason, the failure scenario, the other cases, the evidence, and the fix. The comment never names a model, an engine, or an author. With no AI action, the selected messages join as plain paragraphs.
- Read the Jira ticket of a pull request when the pull request opens and when a review starts, with no click. A failed read keeps the saved ticket.
- Reopen the section of **Settings** that you left.
- Keep a document server sign-in in **Settings > Tickets**, with its state.
- Keep the focus on the file tree row that j and k select.
- Remove the First run sessions of the terminal when they exit.

### Removed

- The J, K, A, and D keys of the review inbox.

### Fixed

- Show thin themed scrollbars in every engine of the webview.
- Sign OpenCode in to a document server in standalone mode.

## 0.8.0 - 2026-12-01

### Added

- Read the Jira ticket of a pull request. Crosscheck finds the ticket keys in the title, the body, the branch, and the commits, and reads the parents up to the epic, the siblings, the children, the linked issues, the web links, and the linked pull requests. Turn it on or off in **Settings > Tickets**. The Jira API token stays in a private file of the account.
- Show the ticket in a **Ticket** tab of the **Briefing** section, with a card for the root ticket and its parents and folded groups of the related tickets.
- Write a ticket brief with the requirements of the ticket. The briefing checks each requirement against the diff and lists the changes that no ticket asks for.
- Read the Confluence, Notion, and Figma documents that the pull request and its tickets link, with read-only tools, in Claude Code, Codex, OpenCode, and Antigravity. Claude Code uses your claude.ai connectors first. Sign each CLI in to a document server from **Settings > Tickets**.
- Use the ticket and its links as context of an AI review. A **Context** stage reads the ticket and its documents once, and each engine gets the result in its prompt. When the stage fails, the review goes on without it and the report says why.
- Leave tickets and links out of the AI context with **Leave out of the context** in the **Ticket** tab.
- Suggest the bound repositories that the pull request or its tickets link in **Related repositories**.
- Open ticket keys, linked pull requests, and links of GitHub, Jira, Confluence, Figma, Notion, and claude.ai in the browser. A link to another host shows as text.
- Open the issue forms of the public repository with **Send feedback** in the sidebar.

### Changed

- Highlight code in the diff and in Markdown with the grammars and the color rules that GitHub uses. A `//` comment between TSX props now shows as a comment.

### Fixed

- Keep the Crosscheck tools available to Antigravity CLI reviews.
- Start a review when another build of Crosscheck shares the data folder.

## 0.7.1 - 2026-12-01

### Added

- Post the drafts of every review of a pull request together. When you open **Post review…**, a draft of an older commit whose lines did not change moves to the current commit and joins the post. The dialog lists each draft that stays out, with the reason.
- Show the + and - markers of the diff with **Settings > Appearance > Show + and - markers in diffs**.

### Changed

- Keep the review that you pick in **Previous reviews** for the pull request, also after you open another one or restart the app. The **Changes** tab shows its findings, and the **Brief** keeps the newest review.
- Pick the related repositories of the **Reading plan** with the same selector as the PR explorer, with a clearer explanation of what the search reads and what it can miss.
- Hide the + and - markers of the diff by default, because the color of each line marks the change.
- Keep the drafts of older commits after a post and after **Clean & close review**. They stay until you discard them.

### Fixed

- Keep the sidebar collapsed or expanded when you open or leave a review.
- End long reading plan titles in the **Changes** file list with an ellipsis and show them in full in a tooltip, so the list no longer scrolls sideways.

## 0.7.0 - 2026-11-30

### Added

- Search up to five other repositories of the account from the **Reading plan**. Crosscheck searches the last commit of each selected clone for the symbols that the diff declares, and the AI sees only the matches. The plan shows the status of each repository, and a notice when one of them moves to a new commit.
- Ask **Check affected callers** on a selected change. The AI lists the callers and consumers outside the diff and says which ones break.
- Show the question of each AI answer above the answer in the **Compose** sources.
- Confirm before you remove a draft comment, from the draft card, the comment field, or a detached draft.

### Changed

- Ask for a reproduction test before **Verify**, **Challenge**, or **Expand** confirms a finding. Challenge and the critique of an adversarial review use the same falsification rules, and a guard refutes a claim only when it runs before the failure.
- Make AI reviews read the consumers of each changed value, list deleted guards, flag weakened test gates and broken promises of the description, and keep the severity at the impact they show.
- Keep identifiers, numbers, and the trigger condition in **Shorten**, and name what deleted code protected in **Explain change**.

### Fixed

- Show the + and - markers of the diff in every theme. Seven themes hid them, so color was the only sign of an added or a deleted line, and the high contrast themes drew them over the first character of the code.
- Merge the selected sources into one structured comment or reply. Before, the result read as the messages one after the other, and a merge on a GitHub thread lost the thread.

## 0.6.2 - 2026-11-30

### Added

- Delete earlier reviews one by one from **Previous reviews**, or all at once with **Delete all reviews**. The confirmation lists each run with pending items. A running review stops first, and the draft comments and chats of its findings stay.
- Show the images of a PR description, and open any image of a Markdown view in an expanded preview, also from the keyboard.
- Play the workflow film on the website, and show the Verify, refinement, and review merge screens in the user guide.

### Changed

- Show the PR or folder details above the review tabs, so the tabs stay apart from the details at every width.
- Keep the status of each open review visible in the expanded sidebar, and move **Local folders** to a row at the end of **Open reviews**.

### Fixed

- Keep **Start review** on, and list what blocks it in a warning above the button. Before, the button was off with no reason for a local folder with no chosen change, a missing engine, or an engine with a problem.
- Give the buttons of a confirmation dialog, such as **Stop session**, the same height as other buttons of their size.

## 0.6.1 - 2026-11-28

### Added

- Show each review in three tabs: **Brief**, **Changes**, and **Review**. The header keeps **Post review** as its one primary action, and moves Refresh, Worktree, Clear PR, and Close review into a menu.
- Guide each review from the **Brief**: a verdict with the next step, **Prepare review** to write the briefing and the reading plan in one run, and the **Reading plan**, **Briefing**, and **Quiz** sections, each with a running indicator on its tab.
- Write a structured briefing: the summary and the why, the claims of the author checked against the code, what changes, a **What to check** list, open questions with **Work it out**, behavior before and after, the call flow, and an AI score. Show the AI briefing and the description of the author in separate tabs.
- Order the **Changes** file list by the reading plan, with a Plan or Tree switch.
- Triage AI findings, GitHub threads, and your drafts in one inbox on the **Review** tab, with filters, groups, and the J, K, A, and D keys. Dismiss a finding with a reason that the PR keeps.
- Write a comment from a finding or reply to a thread on one **Compose** screen, with the finding, the thread, the debate, and the AI answers as sources, and AI actions such as Shorten, Add suggestion, and Change the tone.
- Keep many chat conversations per PR, each started from the whole PR, a message, a finding, or an answer, with the engine, model, and effort of each answer.
- Show a stack rail on every tab of a PR in a native GitHub stack, with the state, the checks, and your progress of each layer, and the stack actions in one menu. Move between layers with Shift+J and Shift+K.
- Pick the adversary engine of **Dispute with adversary**.
- Filter the file tree, mark a file as reviewed from its row or with Space, and mark or fold every file from the tree menu.
- List every earlier review in **Previous reviews**, also failed and stopped ones, and open them while a review runs.
- Download the repository list in batches during onboarding, so the palette and the repository picker show repositories sooner.

### Changed

- Download updates in the background and show **Restart to update** when the download is ready. Offer the changelog once after restarting.
- Keep the file tree always visible, show a chain of single folders as one row, and show the comment and finding counts after the file name. The file tree no longer lists the files of the other PRs of a stack.
- Collapse the side panel to an icon rail instead of hiding it, and move **Open in a window** and the collapse button into its tab row.
- Show the running review with each stage and its time, and one panel per engine whose sections line up with the other engine. Show the run configuration in a collapsible section at the end of the view.
- Use the full width for the Brief and the Review tab, and size the Brief columns from the space they have.
- Keep the flame style for **Start review** and AI work in progress only.
- Show **New** in the chat only when it starts a new conversation.
- Redesign the website and the user guide, and capture every screenshot again from the current app.

### Fixed

- Keep every earlier AI review of a PR. A finished review deleted the earlier runs and their findings.
- Show the drafts of an earlier review of an older commit when you open it.
- Align the Stop button and the engine picker in the header of each Brief section.
- Keep write permissions when installing from the macOS disk image, and detach the disk image after an error.
- Retry starting a process when the system reports the file as busy.

## 0.5.0 - 2026-11-27

### Added

- Check for updates automatically at startup. Crosscheck shows a dialog only when a new version is available, and an offline start stays silent.
- Show the app version in the title bar, next to the Crosscheck name.
- Add a "Clean & close review" button after you submit a review. It marks every file as reviewed, saves the commit for "Since last review", discards leftover drafts, and closes the review.

### Changed

- Download updates from the public Crosscheck releases, and point the About menu link to the Crosscheck website.
- Show watch states and unseen counts as colored badges in the Watches table, tint PR labels with their GitHub color, and align badges and columns across the PR Explorer, Stack, Revisit, Worktrees, and Settings tables.

### Fixed

- Explain how to fix the install when you check for updates while Crosscheck runs from a read-only location, such as the disk image on macOS or a read-only folder for the AppImage, instead of failing after the download.

## 0.4.1 - 2026-11-26

### Added

- Keep conversation history across follow-up questions on selected diff lines and comments.
- Compare responses from additional AI engines alongside the primary engine in line Q&A, using a growing question box where Enter submits and Shift+Enter inserts a newline.
- Add interactive sort controls to the PR Explorer, with click to sort or flip direction and Shift+click for multi-column sorting.
- Show pull request age tags with stale and old warnings in the PR Explorer, Watches queue, and Stack view.
- Open a pull request or local folder review by double-clicking its row in the batch queue.

### Changed

- Switch the default Modernist and Dark theme accents to Teal and adjust background colors so all accent presets meet WCAG AA 4.5:1 contrast.
- Align Stack view columns (GitHub, Checks, You, Age, Updated) with the PR Explorer, improve responsive PR Explorer columns, simplify the batch triage header, and widen the Worktrees status column so badges do not clip.

### Fixed

- Keep the comment composer anchored beside the selected element while scrolling a rendered HTML preview, and show a "Selecting..." label while element selection is active.

## 0.4.0 - 2026-11-26

### Added

- Review multiple pull requests or local folders in one batch from the PR Explorer, Watches, Revisit, or Stack view, running items in parallel or bottom-up for stacks with live progress and finding triage.
- Preview HTML files directly in the diff or in an external browser with two-way comments that map rendered selections to source lines and display source notes as pins on the page.
- Render Markdown diagrams and code blocks in the diff with pan, zoom, and a detached visual window, and highlight word changes, list items, table rows, and code lines in Markdown diffs.
- Add Antigravity CLI (`agy`) support for AI reviews and actions, including automatic workspace MCP server attachment on startup.
- Add a first-run setup wizard for new accounts covering appearance, projects folder, AI engines, and default editor, plus a persistent banner until a projects folder is configured.
- Allow selecting a primary review skill separately from additional skills per review, per preset, and per engine in adversarial mode.
- Group Revisit entries by repository in collapsible sections, support revisiting local folders with notes, add All, Inverse, and None selection controls for batch reviews, and add confirmed cleanup actions for merged, closed, or all entries.
- Add a "Challenge the finding" action that checks claims for counterexamples in a fresh session, show structured verification verdicts and proposed redrafts, and add a stop button for running AI comment actions.
- Enable Verify, Explain, and Ask AI actions directly on published inline review comments in the diff and Comments view.
- Add "Dispute with adversary" to escalate a finished standard review to an adversarial review with the same configuration, and show "Review done: no findings" when a review completes without findings.
- Ask for confirmation before reopening merged or closed pull requests and offer to clear their local review data.
- Allow deleting individual unposted review summaries in Drafts and show both draft comment and review summary counts in the Drafts header.

### Changed

- Run Stage 2 adversarial critiques in a fresh session without the PR description or Stage 1 history, require code citations (file, line, and quote) for refuted critiques, non-duplicate confirmations, and defenses, and render those citations in review discussions.
- Load the last review's approved instructions, skills, and MCP servers in every AI action, and reuse the original run's configuration when rerunning or retrying a review.
- Apply a shared view header across Tools, Settings, Worktrees, and review views, stack worktrees above the terminal pane, compact the post-review confirmation, include severity and category in merged finding headings, require confirmation in the engine picker popover, default comment actions to the configured action engine, add tooltips to AI action buttons, and improve draft PR and count readability.

### Fixed

- Accept any AI CLI version at or above the minimum supported version instead of warning on unverified newer releases.
- Show the matching target row in the command palette when pasting a pull request link or local path instead of "Nothing matches".
- Reset cached queries and live state (runs, answers, and unsent comments) when an auth check or external CLI switch changes the active GitHub account.
- Use the full-resolution app icon for the desktop window on macOS and Linux, show the Crosscheck logo in the title bar, and use the theme accent in the account selector.
- Update saved answers and deleted pending GitHub comments optimistically so concurrent refetches do not restore removed items, rolling back on failure.
- Load the local folder's setup instead of a pull request setup when updating a local folder briefing.
- Scan repositories automatically when saving a new projects folder in onboarding or Settings.

### Security

- Serve rendered HTML previews from pinned git commits with `X-Content-Type-Options: nosniff` and a strict Content Security Policy that blocks network access and disables page scripts by default.
- Reject unapproved repository instruction files across both review runs and all AI actions.

## 0.3.0 - 2026-11-23

### Added

- Add a Command palette (`Cmd+K` on macOS, `Ctrl+K` on Linux and Windows) in the top title bar to open PR URLs, `owner/repo` references, repositories, local folder paths, recent reviews, views, and commands.
- Add a Repositories view to filter repositories, bind local clones, manage scan roots, edit per-repository settings, and open a bound repository in an editor, file manager, or terminal shell.
- Add an Open reviews section in the sidebar that tracks active PR and local folder reviews with live AI run status, draft counts, and file review progress.
- Add the Modernist light theme with five accent presets and make it the default theme for new installations.
- Sync PR file reviewed marks with GitHub so marking or unmarking a file updates its viewed state on GitHub.
- Add per-event desktop notification settings for AI reviews (done, failed, stalled), review posts, preparation commands, and watch matches, with background-only mode, system sound on macOS and Linux, and a test notification action.
- Add an "Add as comment" dialog with an AI Merge action that combines selected finding and thread messages into one review comment.
- Add per-repository default AI instructions with a choice of how to combine them with preset instructions.
- Make file and line references inside AI Markdown output clickable so they open the matching file and line in the diff.
- Add a PR detail preview pane in the PR Explorer showing the summary, checks, worktree status, and revisit note for the selected pull request.
- Add an "All files" and "Current file" filter to the PR Comments panel and support jumping to a diff line from a detached panel window.
- Add the AI review plan to local folder reviews.
- Add a "Review a local folder" button to the empty start page and the signed-out setup gate when Git is installed.
- Show the detected executable path on each AI tool card in Tools & connections, and add a "Check Codex and retry" recovery action when macOS blocks the Codex sandbox helper at startup.

### Changed

- Redesign the desktop layout with an overlay title bar, a reorganized sidebar (`Work`, `Open reviews`, and `Workspace`), and a shared "Find work" header across Explorer, Watches, and Queue.
- Reorganize the review workspace into top-level Overview, Changes, AI review, and Stack tabs. Overview combines review stats, a six-section AI briefing, a numbered review plan, an inline quiz with score summary and answer cards, checks, and review tools. AI review uses a full-width layout with Run and Findings tabs and a master-detail findings list.
- Combine Worktrees and Terminal into a unified "Worktrees and terminals" view with a collapsible disk cleanup drawer.
- Collapse the main sidebar automatically when opening a PR or local folder review and restore its previous width when leaving.
- Make the PR conversation section collapsible in the Comments panel and tighten the layout of comment thread cards.
- Unify local folder AI finding cards with PR finding cards so local findings support folding, opening in a dialog with code context, summarizing, editing, and adding to or removing from the review.
- Rename the default text size option in Settings > Appearance from "Default" to "Normal".
- Standardize the review voice across AI prompts that generate review comments so suggestions stay collaborative, concise, and specific.
- Update the AI review prompt so models continue reviewing with available evidence when a sandbox blocks a validation command.

### Removed

- Remove the sidebar repository picker dialog in favor of the Repositories view and the Command palette.

### Fixed

- Re-read the login shell `PATH` when checking AI tools in Tools & connections and pass that updated `PATH` to new AI terminal sessions so moved or Homebrew-installed CLIs work without restarting.
- Pass the application data directory explicitly to the built-in MCP server so AI CLIs running with an isolated `HOME` can locate their task files.
- Restore the side panel in the main window whenever a detached panel window closes, even if the detached window page failed.

## 0.2.2 - 2026-11-19

### Added

- Add a Remove action for each local folder in the collapsed sidebar menu.

### Fixed

- Check whether a registered local folder still exists on disk before opening or refreshing its review, and show an unavailable notice with a button to remove the record or retry on error.
- Close detached report windows for a local folder when that folder is removed.
- Clear project trust approvals, finished in-memory runs, and cached history, session, and settings data when removing a local folder, and allow removing folders that no longer exist on disk without failing on git cleanup.
- Serialize worktree locking around local folder removal, snapshots, preparation, shells, review marks, and project approvals, and block folder removal while a finished review task is still writing results.

## 0.2.1 - 2026-11-19

### Changed

- Require confirmation before removing a local folder, and explain that files on disk stay untouched.
- Refuse to remove a local folder while an AI review, AI action, or preparation command is running for it, and show the reason in the confirmation dialog.

### Fixed

- Replace raw GitHub network error messages with a clear connection notice and retry button across the PR explorer, PR header, description, setup screen, error boundaries, and sidebar profile card.
- Show a retrying state on route error retry buttons to prevent duplicate retries.
- Stop active agent, shell, and preparation terminal sessions, delete runs, history, and quiz data, clear saved local drafts and cached queries, and navigate back to the start page when removing a local folder.
- Stop preparation terminal sessions alongside agent and shell sessions when cleaning up a pull request worktree.

## 0.2.0 - 2026-11-19

### Added

- Review any local git folder from the expanded or collapsed sidebar, including while signed out of GitHub (AI, terminal, and GitHub features still require sign-in).
- Pick any contiguous commit range with click and Shift-click, compare two local branches, and select individual staged or unstaged files for local review.
- Run AI reviews on local folder selections using an isolated snapshot worktree so ongoing edits do not change what models read.
- Use the full review side panel for local folders: AI review, local comments with "Copy fix prompt", AI line and comment actions, "Refine with AI" draft chat, Chat, Briefing, Quiz, commit message descriptions, detached panel and report windows, mark-as-reviewed / "Since last review" diff scope, preparation commands, and "Open in" editor, file manager, or terminal shell actions.
- Summarize changes since a saved PR briefing on demand when new commits arrive on a forward range, while keeping the original briefing.
- Generate an on-demand AI review plan for a pull request based on diff evidence such as file roles, public symbols, and untested source files.
- Support manual on-demand preparation commands with optional names from a "Run command" menu on pull request and local folder pages.
- Run AI reviews for a pull request and distinct local folders in parallel, with desktop notifications on completion or failure that jump directly to the AI review tab.
- Show skill groups as checkboxes (including partial selection states) in the review form.

### Changed

- Run each preparation command in its own interactive terminal session in the Terminal view so interactive prompts such as `sudo` work directly.
- Configure Claude Code, Codex, and OpenCode natively per review session with repository instructions (`AGENTS.md` or `CLAUDE.md`) and selected skills, falling back to built-in language review rules when a repository has no instructions file.
- Raise minimum supported AI CLI versions to Claude Code 2.1.295 and Codex 0.156.0.
- Block starting a Claude Code review until Claude Code trusts the run folder, with an "Answer in Terminal" action in the review form.
- Show standard and adversarial report findings under a shared Comments format with severity, title, and location links, and shorten project source and preparation approval warnings.
- Load the full OpenCode model catalog via `opencode models` (removing the OpenCode effort selector while preserving previously saved variants).
- Refresh AI CLI model catalogs automatically at startup and during setup checks, and show model-loading errors on AI tool cards.
- Limit the review form preset selector to presets only, use switches for on/off settings in presets and follow-up questions, and apply consistent status tones and reduced-motion behavior to review badges across views.

### Fixed

- Sign macOS release and local app bundles with a self-signed certificate so macOS no longer reports the app as damaged and preserves app permissions across updates.
- Prevent horizontal scrolling in the sidebar, file tree, and local change list by truncating long names with full-path tooltips.
- Make truncated labels accessible to keyboard users through focusable tooltips across the explorer, checks, review answers, settings, and worktrees.
- Prevent concurrent local folder tasks on different selections from shifting a shared snapshot worktree while another task reads it.
- Grant missing permissions for opening a local folder in an editor or file manager, and hide the unsupported context preview option on local folders.
- Persist terminal detach, terminal font loading, and syntax highlighting errors to the app log with bounded stack traces.
- Report an explicit error when a GitHub review thread or reply mutation returns an empty response instead of silently succeeding.
- Preserve local review session setups when an AI action requires a different setup, clean up failed session folders, preserve user `HOME` for local Codex MCP servers, and handle CRLF/BOM skill frontmatter.

### Security

- Disable `core.fsmonitor` and optional git locks on all git invocations so untrusted repository configs cannot execute arbitrary programs.
- Redact GitHub tokens, bearer credentials, and URL credentials, query strings, and fragments from persisted error logs.
- Require user approval of new or modified repository instructions (`AGENTS.md` or `CLAUDE.md`) before enabling AI review start.
- Pass pull request and folder metadata to preparation commands via `CROSSCHECK_*` environment variables rather than interpolating untrusted values into command lines.

## 0.1.0 - 2026-11-16

### Added

- **Desktop builds and updates**: Install Crosscheck on macOS (Apple silicon) and Linux (x86_64 AppImage) via the install script, and check for updates from the app menu.
- **PR explorer, watches, and queue**: Search and filter pull requests across repositories with CI check status, save searches as background watches with unread badges and opt-in notifications, triage matches in the Queue, and save personal PR follow-ups with private notes.
- **Isolated worktree diff viewer**: Open each pull request in its own git worktree, read split, unified, or formatted Markdown diffs, track per-file review progress with "Since last review", and open worktrees in an editor or the integrated terminal.
- **Native GitHub stacks**: Navigate stacked pull requests, act on multiple PRs in a stack together, and merge a confirmed stack prefix in one operation.
- **Drafts and controlled GitHub posting**: Write line-range, file, and PR-level drafts that persist across restarts, inspect and recover older draft snapshots, manage GitHub pending reviews, and submit Comment, Approve, or Request changes only after confirming the exact text.
- **Standard and adversarial AI reviews**: Run single-engine reviews or two-engine adversarial reviews with rebuttal and consensus using Claude Code, Codex, or OpenCode, with presets, skills, MCP servers, context preview and trimming, and detachable side panels and report windows.
- **PR briefings, quizzes, and inline AI help**: Generate on-demand PR briefings and comprehension quizzes, ask one or several AI engines about selected lines side by side, chat about a PR, and draft or refine comments and thread replies with AI assistance.
- **Workspace, accounts, and themes**: Switch between GitHub CLI accounts with separate local data, clone or bind local repositories, export and import settings, customize light, dark, high-contrast, or IDE themes and text size, and inspect logs or reset app data.

### Security

- **Untrusted PR isolation**: Disable git hooks on every git call, start AI CLIs outside the worktree with restricted read scopes and no shell or write access, and require explicit approval before running preparation commands or loading repository skills, plugins, and MCP servers.
- **Token containment**: Keep the GitHub token in memory only and exclude it from AI CLI environments, logs, error messages, and exported settings.
- **Safe rendering and path validation**: Escape untrusted PR and AI text, sanitize Markdown before rendering, enforce a strict Content Security Policy, and reject symlinks or config paths that escape repository and worktree boundaries.
