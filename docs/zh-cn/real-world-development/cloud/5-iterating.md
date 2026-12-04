---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 检查工作

在整个实验过程中，你与 GitHub Copilot 协作处理了多个任务，以改善用户体验并添加功能。你让 Copilot 为代码添加文档、构建供设计团队迭代的相关游戏功能，以及实现包括高对比度和浅色模式切换开关在内的无障碍功能。现在查看代码更改；如有必要，向 Copilot 提供反馈以改进结果。

### 场景

如前面多次强调的，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要检查生成的代码，并遵循常规 DevOps 流程。基于这一点，在为团队其他成员开启评审前，先查看 GitHub Copilot 针对代码文档、相关游戏功能和无障碍功能所提出的更改。

## 安全性与 GitHub Copilot 云代理

由于 Copilot 云代理会在没有监督的情况下异步执行任务，因此我们设置了一些安全限制，以确保操作安全。这些限制包括：

- Copilot 对存储库只有读取权限，对用于提交代码的分支才有写入权限。
- 云代理在 GitHub Actions 中运行，并在其中创建独立的临时环境进行工作。
- 任何 GitHub Actions 工作流都必须由人工批准后才能运行。
- [默认情况下，外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 检查生成的文档

先查看 GitHub Copilot 云代理生成的第一个拉取请求（PR），也就是为代码添加文档的 PR。你将通过 GitHub.com 上的标准 PR 界面完成检查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云代理的防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟，可以趁此休息一下，或回顾目前学到的内容。

4. 拉取请求准备就绪后，选择 **Files changed** 选项卡并检查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新更新的代码，其中包括新生成的 TSDoc 文档注释及其他文档。具体更改会有所不同。

    检查更改时，留意 TSDoc 文档注释、TypeScript 约定和注释头。这些内容来自你在练习 2 开始时查看的自定义说明文件。

6. 检查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准的指示器。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 你应该会看到工作流进入拉取请求检查列表的队列。如果一切正常，单体 Astro 应用的项目检查就会通过。这可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作处理拉取请求并非单向操作。你可以像对待其他团队成员一样，在拉取请求评论或代码行内评论中提及 Copilot。Copilot 会读取这些评论，并启动新的会话来处理请求。由于结果并非确定性的，我们无法规定必须提出什么要求。你可以让 Copilot 更新以下内容：

- 为每个代码文件顶部添加简要说明文件用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 添加评论，请求修改生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上面的任一想法，也可以针对代码库中的文档提出其他修改建议。
2. 选择 **View Session**，观察 Copilot 如何执行工作。留意 Copilot 会启动新会话来完成更新。
3. 可以选择 **Back to pull request** 返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中会出现新的提交。
5. 选择 **Files changed** 选项卡检查更改。

你可以继续迭代，直到满意为止。完成后，可以将 PR 从草稿转换为准备评审状态，并将其合并到 main 分支。

![将 PR 转为准备评审状态](../../../_images/ex7-ready-for-review.png)

## 检查相关游戏功能

现在返回 Copilot 为解决“在游戏详情页显示相关游戏”问题而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，检查生成的代码。
5. 检查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流正在等待批准的指示器。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 你应该会看到工作流进入拉取请求检查列表的队列。如果一切正常，单体 Astro 应用的项目检查就会通过。这可能需要几分钟。
9. **可选：** 你也可以在 Codespace 中切换到此分支，手动测试相关游戏功能。前往 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，你可以通过迭代让 Copilot 云代理继续修改。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加注释头和 TSDoc 文档注释（请记住，这项任务是在你更新自定义说明**之前**分配的！）。和之前一样，可以在 **Conversation** 选项卡中添加评论提出要求，Copilot 会读取评论并启动新会话。

## 检查无障碍功能

最后，检查通过无障碍自定义代理实现的功能。这个 PR 应包括练习 3 中分配的高对比度模式，以及练习 4 中在任务控制中心提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟。

4. 选择 **Files changed** 选项卡，检查生成的代码。
5. 检查实现，尤其留意：
   - 用于切换模式的 UI 组件。
   - 使用本地存储保存用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 检查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准的指示器。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 你应该会看到工作流进入拉取请求检查列表的队列。如果一切正常，单体 Astro 应用的项目检查就会通过。这可能需要几分钟。
10. **可选：** 可以在 Codespace 中切换到此分支，手动测试无障碍功能。前往 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换开关，确认功能正常，并且页面重新加载后设置仍然有效。

留意无障碍自定义代理如何引导 Copilot 按照无障碍最佳实践实现功能。如果发现任何无障碍问题或改进点，可以像处理前面 PR 时一样，在评论中提及 **@copilot** 并请求修改。

## 可选练习 — 继续委托任务

云代理最适合处理真实的待办事项，让你能转而专注于其他工作。继续练习这种方式：在存储库中创建几个新问题并分配给 Copilot。可以尝试以下内容：

- 在游戏详情页中创建支持者兴趣表单。
- 为游戏列表页添加分页功能。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云代理实验。在这些课程中，你：

- **检查了此存储库自带的自定义说明文件**，以便之后了解它们对云代理输出的影响。
- **将问题分配给 Copilot 云代理**，观察它设置环境、制定计划并异步执行任务。
- **创建并使用了无障碍自定义代理**，添加高对比度和浅色模式切换功能。
- **使用 Copilot 代理页面作为任务控制中心**，监视并引导无障碍会话。
- **检查并迭代了云代理的拉取请求**，通过提及 `@copilot` 请求修改并批准工作流。

## 回顾和后续步骤

你已完成云代理实验。如果想继续探索，其他实验也可以补充本次所学内容：

- 🖥️ **[VS Code 实验](../../vscode/)** — 在 IDE 中直接体验 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 实验](../../cli/)** — 在终端中发布两个经过审核的更改，使用 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云代理桥接。

在自己的存储库中，可以尝试以下后续任务：

- 将重构或测试覆盖率问题分配给云代理。
- 为其他领域创建自定义代理。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
