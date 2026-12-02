---
title: "第 2 课 - 添加星级评分：快速改进"
description: "使用 Copilot CLI 修改游戏卡片，在转发端口的浏览器中检查更改，并将其合并为你的第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过会话后，现在来对项目进行第一次更改。这次更改范围很小：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示评分。你将让智能体显示已有评分、审查更改，并将其合并为你的第一个拉取请求。

本课将完成以下内容：

- 在功能分支中开始专注于某项工作的 Copilot 会话。
- 让智能体对项目进行小幅更改。
- 使用 `/diff` 审查更改。
- 运行应用，并在转发端口的浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，而且游戏详情页已显示评分。不过，主页上的游戏卡片只显示标题、类别、出版商和说明。作为热身，你将让智能体在每张卡片上显示已有评分。这项更改小且独立，非常适合作为第一次会话练习。

## 会话结构

**会话**是你使用 Copilot CLI 处理任务的地方。与 Copilot 应用不同，常规 CLI 会话使用终端中当前检出的仓库和 Git 分支，而不是创建专用 worktree。保存会话后可以稍后继续相同讨论；文件和分支仍是磁盘上常规的 Git 状态。

会话中包含三项内容：你输入的提示和智能体的回复、智能体探索和编辑文件时的工具活动，以及可通过 `/diff` 检查的更改。

## 开始会话并请求更改

现在开始一个新会话，着手实现功能。

1. 返回 Codespace。
2. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未启动，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 开始新会话，然后按 <kbd>Enter</kbd>。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目，找到用于显示游戏详情的文件，并创建所需代码。你已通过 Copilot CLI 添加了新功能！

## 审查 diff

所有 AI 生成的更改都应在合并前审查，即使更改很小也不例外。现在在 Copilot CLI 中查看更改。

1. 输入 `/diff` 并检查所有更改的文件。
2. 确认游戏卡片在有评分时显示数字，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖了两种状态。
4. 查看 Copilot 执行的检查结果，并让它修复任何失败项。
5. 审查完成后，按 <kbd>Esc</kbd> 退出 diff 屏幕。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的输出具有概率性而非确定性，因此实际代码可能不同。请检查行为，而不是期待完全相同的实现。

## 检查更改

不能只阅读代码就假设它能正常工作。让 Copilot 启动网站，以便在 Codespaces 转发端口打开的浏览器中检查更新后的用户界面 (UI)。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 显示端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示五分制评分。
4. 返回 Copilot，让它停止刚才启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已创建。现在创建拉取请求 (PR)，将代码合并到项目中。

1. 让默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 创建 PR 时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL 以打开 PR。
4. 审查更改的文件和检查结果。
5. 准备就绪后，选择 **Merge pull request** 并确认合并。
6. 返回 Codespace，并使用 `/exit` 退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你使用 GitHub Copilot CLI 发布了第一个更改。具体来说，你：

- 在功能分支中开始专注于某项工作的 Copilot 会话。
- 让智能体对游戏卡片进行小幅更改。
- 使用 `/diff` 审查更改。
- 运行应用，并在转发端口的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选 issue 开始并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
