---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债问题，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期积压的功能请求。GitHub Copilot 云代理专为更新代码、添加功能等任务而设计，并能自主完成这些工作。任务完成后，代理会生成一个草稿 PR，供开发者审核。这样可以将繁琐任务交给代理，加快开发进度，并让开发者专注于更重要的工作。

你将探索 Copilot 云代理的以下功能：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 了解问题范围清晰的重要性。
- 将问题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债需要处理。最初受雇开发网站的承包商没有留下完善的文档——事实上，代码完全缺少文档。首先，他们希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队准备改善游戏发现体验。他们希望每款游戏的详情页都显示相关游戏，也就是同一类别中的其他游戏，让用户可以继续浏览。他们暂时不需要完善的实现，只需要一个用于用户体验验收测试的版本。目前这是一个阻碍，但还有优先级更高的问题。

这两类任务经常会被降低优先级，很适合交给 Copilot 云代理处理。云代理可以在后台异步完成任务，让开发者专注于其他工作，之后再回来检查 Copilot 的成果并确认一切符合预期。

## 介绍 GitHub Copilot 云代理

[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发者一样在后台执行任务。就像与人类开发者协作一样，你可以通过多种方式启动任务，其中包括[将 GitHub 问题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始处理任务。你可以在 Copilot 会话进行时或完成后查看详情。解决方案准备好供审核时，Copilot 会在拉取请求中通知你！

## 明确任务范围的重要性

GitHub Copilot 没有魔法——它无法替你思考。看似简单的操作，深入分析后也会发现复杂性，因此[请仔细界定交给 Copilot 云代理的任务范围][cloud-agent-best-practices]。将它视为 AI 结对程序员：分阶段处理、学习、尝试并根据结果调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义说明

前面的练习介绍了自定义说明及其如何指导 Copilot。如果你已完成自定义说明的实践练习，就已经见过 `.github/copilot-instructions.md` 的作用；如果还没有，现在正好快速查看一下。将任务分配给 Copilot 云代理之前，先以只读方式检查此存储库中已有的说明文件，之后就能留意它们的效果。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其留意 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将这些说明限定为 `**/*.test.ts` 文件。

接下来，将 `Code lacks documentation` 问题分配给云代理时，观察生成的 PR 是否遵循 TSDoc 文档注释、TypeScript 约定和注释头要求。稍后的练习中，我们还会在检查 PR 时再次指出这些内容。

## 为 Copilot 云代理设置开发环境

无论由谁编写代码，通常都需要准备特定环境并运行一些设置脚本，确保一切就绪。将任务分配给类似软件工程师（SWE）的 Copilot 时也是如此。

云代理使用 [GitHub Actions][github-actions] 环境来执行任务。你可以通过创建一个[专用设置工作流][setup-workflow]来自定义环境，该工作流配置在 `.github/workflows/copilot-setup-steps.yml` 中，并在代理开始工作前运行。这样可以提供所需的开发工具和依赖项。实验流程已提前配置好该工作流，为学习提供便利。它确保 Copilot 可以使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移和填充数据的单体 Astro 应用 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub 工作流文件类似，但有几点值得注意：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求之前，GitHub Actions 会先运行此作业。
- 留意 `workflow_dispatch` 触发器。它可以让你在存储库的 **Actions** 选项卡中手动运行工作流。这有助于测试工作流是否成功，而不必等待 Copilot 启动它。

## 添加文档

大家都知道文档的重要性，但大多数项目的信息要么已过时，要么完全缺失。这类技术债很容易无人处理，降低工作效率，也增加维护代码库或帮助新成员加入团队的难度。Copilot 很擅长生成文档，因此非常适合将这类问题交给 Copilot 云代理。它会在后台生成所需文档，稍后的练习中你会回来检查结果。

1. 在新浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 创建新问题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将问题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求（PR），标题类似于 `[WIP]: Code lacks documentation`。如果列表中还没有新的 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，你应该会看到 Copilot 创建的待办事项列表。

> [!NOTE]
> Copilot 创建的待办事项列表可能需要几分钟才会显示在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定最佳处理方案。

13. 查看待办事项及 Copilot 将要执行的任务。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理问题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 你可能需要刷新页面才能看到更新后的状态指示器。

16. 留意会话中的实时过程：Copilot 会探索代码并了解当前状态，暂停思考并确定合适的计划，然后编写代码。

这可能需要几分钟。Copilot 云代理的主要目标之一是异步执行任务，让我们能专注于其他工作。现在正好利用这一点：先给云代理分配另一项任务，然后我们开始为应用编写新功能。

## 为游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云代理的一大优点是可以拆分工作：你专注于一组任务时，它可以处理另一组任务。为设计团队添加相关游戏部分也许不需要很长时间，但仍可以把这段时间用于其他工作。现在将任务分配给 Copilot 云代理！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将问题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，问题中的第一条评论旁边会出现一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理问题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二项请求！Copilot 云代理的工作方式类似于软件工程师（SWE），因此无需主动监视；等它完成后再检查即可。接下来，我们来创建并使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云代理][copilot-agents]。使用云代理，可以将问题分配给 Copilot，让它异步处理。你可以用 Copilot 处理技术债、创建新功能，或协助将代码从一种框架迁移到另一种框架。

你探索了以下概念：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 了解问题范围清晰的重要性。
- 将问题分配给 Copilot。

Copilot 在后台处理任务时，我们可以开始创建和使用自定义代理。[Copilot 云代理还可以使用 MCP 服务器][cloud-agent-mcp]，并可使用自定义说明；这些内容已在前面的模块中介绍。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
