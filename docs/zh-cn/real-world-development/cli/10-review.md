---
title: "第 10 课 - 回顾和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在 Tailspin Toys 的连续工作流中使用了 GitHub Copilot CLI。你完成了以下工作：

- 准备 Codespace、安装 Copilot CLI、探索项目，并找到预先创建的筛选 issue。
- 添加星级评分，在转发端口的浏览器中检查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选 issue 开始，在 Plan 模式中确定方案，在 Autopilot 模式中实现功能，并在 Interactive 模式中审查结果。
- 使用自定义指令指导智能体，定制现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并使用它在真实浏览器中检查筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，用于评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于上下文、模型、共享和可选云端委派的斜杠命令。

## 已交付的内容

本研讨会有两个 PR 里程碑，分别使用从更新后的 `main` 创建的独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating`，并明确显示尚无评分的状态。
2. **筛选和质量工作流：** 实现筛选，更新指令并将其应用于功能，定制 `quality-checks` 报告，创建 QA 配置，并添加相关测试。

从规划筛选功能到创建 PR，你一直使用同一会话和分支。为了简化研讨会，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及通过 MCP 使用 Copilot 探索浏览器。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。创建 PR 前，QA 智能体将这些结果与需求和测试覆盖率审查汇总起来。

新增测试应解决实际缺口；QA 运行后不需要添加测试也可能是正确的。授权合并前，请审查代码和证据；更改后，更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了指令、定制了技能、创建了 QA 配置，并配置了 MCP 服务器。可以在多个会话中复用这些自定义设置，并根据团队需求调整。指令用于设定标准，技能用于描述可重复的任务，自定义智能体用于定义专门职责，MCP 服务器用于连接外部工具。请检查实际更改和工具结果，而不只是智能体的摘要。

根据任务选择**模式和模型**。在开始实现前使用 **Plan** 思考方案；对范围明确的更改使用 **Interactive**，以便持续参与；对范围清晰的任务使用 **Autopilot**。日常编辑可选择速度更快的模型，复杂任务则选择能力更强的模型。

上下文和基础设施同样重要。清楚说明要构建*什么*、*为什么*以及*如何*构建，会显著影响结果。

## 更多可探索的功能

你已经完成核心工作流。还可以试试以下 CLI 功能：

- 使用 `/review` 请求代码审查智能体分析更改。
- 使用 `/rubber-duck` 讲述问题并获得另一种观点。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离其他任务。
- 使用 `/delegate` 将任务委派给 GitHub Copilot 云智能体。

## 后续步骤

提升工具使用能力的最佳方法就是持续使用它。可以将它用于生产代码、个人项目，或那个多年来一直想做的小应用。与团队分享经验，也向团队成员学习。还可以继续探索文档。

如果要从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，请查看 [VS Code 研讨会][vscode]、[GitHub Copilot 应用研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
