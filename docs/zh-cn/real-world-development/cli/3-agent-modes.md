---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确定方案，使用 Autopilot 根据 issue 实现筛选功能，并使用 Interactive 审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们先在项目中添加了一个小功能，但更大的更改需要更完善的流程。GitHub Copilot CLI 可以配合组织现有的工作流程，帮助我们以正确的方式构建正确的内容。本课将介绍智能体驱动开发流程，也是本系列多节课中的第一节：从 issue 开始创建新功能，确认代码有效、功能符合预期，最后成功将更改合并到项目中。

> [!NOTE]
> 接下来处理该功能时，你会继续使用同一会话和分支。通常会针对不同文件类型使用不同分支或 PR，但本研讨会会简化流程，以便重点了解核心概念。

本课将完成以下内容：

- 从 GitHub issue 开始新的 Copilot 会话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发端口的浏览器中手动验证功能。

继续开发该功能时，你还将更新仓库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并创建功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访问者需要按类别和出版商筛选游戏。待办列表中的 issue 描述了该功能，但组合类别等细节需要在编码前达成共识。你将使用 Plan 模式确定这些细节，然后授权 Autopilot 执行范围明确的实现。

## 背景

将 AI 编码智能体引入开发流程，并不会改变基本原则。相反，这些原则变得更加重要。大多数开发者的流程大致如下：

1. 从描述需求的已创建 issue 开始。
2. 规划需要构建的内容。
3. 编写并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码经过审查且持续集成检查通过后，合并代码。

> [!NOTE]
> 具体流程因团队和组织而异，但大多数流程都与上述步骤类似。

遵循这种标准流程，可以确保 AI 生成的代码满足需求，并像手写代码一样经过验证。

## 会话模式

**会话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在模式之间切换：

- **Interactive**：你与智能体协同工作。智能体提出更改建议，并在继续之前等待你的输入。
- **Plan**：智能体先创建计划，且不能编辑项目文件。
- **Autopilot**：智能体自主工作，编写代码、运行测试并不断迭代，直至完成任务。

先使用 Plan 模式并审查计划，然后使用 Autopilot 实现计划。

## 从 issue 开始

开始筛选功能之前，请返回 Codespace 并确认仓库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有 issue。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的 issue。
9. 按 <kbd>C</kbd> 将 issue 添加到提示中，然后返回 **Session** 选项卡。

请注意，提示现在以 `#7`（或类似编号）开头。使用 `#` 可以将 GitHub issue 或拉取请求 (PR) 添加到上下文中。

## 规划筛选功能

通过规划，你可以在交给 Copilot 实施功能或执行任务之前，先确定实现方案。对于复杂任务，花些时间规划通常很有帮助。现在切换到 Plan 模式，让 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的 issue 引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会先探索项目，再确定最佳方案并制定计划。

3. Copilot 可能会询问筛选功能应如何工作。根据自己的偏好回答，没有唯一的正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 滚动查看并审查计划。
6. 如果计划中的任何部分不符合你的决定，请让 Copilot 修改。

## 批准 Autopilot

计划编写并审查完成后，就可以开始实现了。使用 Autopilot 模式让 Copilot 执行任务。

Autopilot 会让 Copilot 持续处理问题，直至它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或当前版本中名称相似的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 查看 Copilot 如何按照计划生成代码并运行测试。

> [!NOTE]
> 批准计划后，实现可能立即开始，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 审查并验证实现

与其他代码一样，生成的代码也需要在合并前审查。我们来审查代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能实现和测试。
3. 将结果与 issue 以及规划时做出的决定进行比较。
4. 审查完成后，按 <kbd>Esc</kbd> 退出 diff 视图。
5. 查看项目检查结果，并让 Copilot 修复任何失败项。

## 试用新功能

代码看起来没问题，但能否正常运行？像之前一样启动应用，然后通过 Codespaces 转发的端口打开网站。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 显示端口 `4321` 可用时，选择 **Open in Browser**。
3. 测试类别筛选、出版商筛选，以及计划中确定的组合。
4. 确认重置和无结果状态符合 issue 和你的决定。
5. 返回 Codespace，让 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你使用不同的会话模式构建并审查了一个功能。本课中，你：

- 从 GitHub issue 开始新的 Copilot 会话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发端口的浏览器中手动验证功能。

接下来，我们将深入了解代码生成方式，并通过[自定义指令][next-lesson]让代码遵循文档化的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
