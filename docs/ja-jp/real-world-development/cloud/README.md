---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[**GitHub Copilot クラウドエージェント**](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent) はクラウドで非同期に動作します。GitHub で作業を割り当てると、クラウドエージェントがバックグラウンドでリポジトリを調べて変更を加え、プルリクエストを開く間、別の作業を続けられます。

この演習では、まずクラウドエージェントが従うカスタム指示を追加し、GitHub issue を割り当てて作業を実装させます。カスタムエージェントを確認して作業の進め方を調整し、エージェント ダッシュボードからセッションを監視して指示します。最後に、エージェントが作成したプルリクエストをレビューし、結果を改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | クラウドエージェントが従うカスタム指示を追加します |
| [2. クラウドエージェント][ex2] | 非同期エージェント | GitHub Copilot クラウドエージェントに issue を割り当てます |
| [3. カスタムエージェント][ex3] | 特化エージェント | カスタムエージェントを確認して使用します |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視して指示します |
| [5. 反復][ex5] | レビュー | プルリクエスト (PR) をレビューし、Copilot の作業を改善して次の手順を選びます |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] アカウントまたは組織で有効になっている Copilot クラウドエージェント

> [!TIP]
> 有料プランを利用していませんか？認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、Model Context Protocol (MCP)、コードレビュー、Copilot CLI が含まれているため、どの環境も完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> クラウドエージェントは **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free では利用できません。Copilot Business または Enterprise の場合、管理者が組織で有効にする必要があります。

> [!NOTE]
> この環境では Model Context Protocol (MCP) を扱いません。Copilot で MCP サーバーを使う方法については、[CLI 環境][cli]または [VS Code 環境][vscode]を参照してください。

## はじめに

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
[cli]: ../cli/
[vscode]: ../vscode/
