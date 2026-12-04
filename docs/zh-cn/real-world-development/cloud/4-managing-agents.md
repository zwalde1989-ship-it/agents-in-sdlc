---
title: "练习 4 - 监视并管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前两项练习中，你让 Copilot 云代理分别处理了三项任务，以改善用户体验并添加功能。云代理虽然设计为异步自主工作，但监视这些任务也很重要。

你可以使用多种工具管理分配给云代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心，你可以查看所有具有未关闭拉取请求（PR）的代理任务、了解它执行的操作，甚至引导进行中的会话。

本课将介绍如何：

- 使用代理页面监视云代理任务。
- 在任务进行期间引导会话，要求添加额外功能。

## 场景

让代理创建高对比度模式后，团队意识到也可以顺便添加浅色模式。由于代理正在更新网站样式并添加切换功能，加入这项功能很合理。现在，你将引导代理同时添加浅色模式和高对比度模式。

## 查看 Copilot 云代理任务

查看当前分配给 Copilot 云代理的所有任务状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。你应该会看到已分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的工作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建环境。
    - 设置 MCP 服务器。
    - 执行完成所分配任务的各种操作。

> [!NOTE]
> 具体显示的步骤会因 Copilot 当前的工作状态和处理方式而异。

4. 同时留意右侧的拉取请求（PR）窗格。你可以在那里查看 PR 和已更改文件，进一步监视任务。

## 引导云代理

现在你已了解活动任务的状态，接下来要求 Copilot 在实现高对比度模式时加入浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现与下方示例类似的消息时，就说明已进入此阶段。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面中突出显示“Steer active session while Copilot is working”对话框的云代理任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会开始处理更新后的任务！完成收到消息时正在执行的具体步骤后，它会将新请求纳入工作流程。

这同样需要几分钟，正好可以暂停一下，回顾目前学到和体验的内容。

## 总结和后续步骤

本课介绍了 Copilot 代理页面，它是监视和引导 GitHub Copilot 云代理任务的中心枢纽。你可以通过这个任务控制中心跟踪所有进行中和已完成的任务、检查正在执行的工作，甚至重定向任务以调整范围或提供额外指导。

你探索了以下概念：

- 使用任务控制中心和代理页面监视云代理任务。
- 重定向正在运行的会话，要求添加额外功能。

Copilot 正在完成无障碍功能。接下来，[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
