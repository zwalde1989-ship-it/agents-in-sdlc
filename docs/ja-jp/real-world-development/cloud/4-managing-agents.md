---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの数回の演習で、ユーザーエクスペリエンスの向上と機能追加を目的とする3つの別々のタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するためのツールは複数あります。その一つが GitHub.com の[エージェントページ][agents-page]です。ミッションコントロールから、開いている pull request (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次の作業を行います。

- エージェントページで cloud agent のタスクを監視する。
- 実行中のセッションに指示を送り、機能を追加する。

## シナリオ

高コントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加するよい機会だと考えました。サイトのスタイル更新と切り替え機能をすでに実装しているので、ライトモードも含めるのが自然です。エージェントの作業に指示を追加し、高コントラストに加えてライトモードも実装させます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状況を確認します。

1. [Copilot エージェントページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。割り当てた次のタスクが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲーム変更用の API を生成する。
    - Web サイトに高コントラストモードを追加する。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。次のような操作が含まれる場合があります。
    - リポジトリからコードをチェックアウトする。
    - Copilot が作業する環境を作成する。
    - MCP サーバーをセットアップする。
    - 割り当てられたタスクを完了するためにさまざまな作業を行う。

> [!NOTE]
> 表示される手順は Copilot の作業状況や選択したアプローチによって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。PR と変更されたファイルを確認し、進行状況を監視できます。

## cloud agent に指示を送る

実行中のタスクを確認できたので、高コントラストモードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. 高コントラストモードの作業を示すセッションを選択します。正確なタイトルは、Copilot が選んだ名前や作業状況によって異なります。

    ![ミッションコントロールのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を始めるまで数分待ちます。次のようなメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中の cloud agent タスクに指示を送るダイアログを示した画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に反映する様子を確認します。

## Copilot の作業を待つ

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順が終わると、新しい依頼を作業の流れに取り込みます。

今回も完了まで数分かかります。これまでに学んだことを振り返りながら待ちましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視し、ガイドする中心的な場所である Copilot エージェントページを確認しました。ミッションコントロールでは、実行中・完了済みのタスクを追跡し、実行内容をレビューして、途中で指示を追加できます。

このレッスンでは、次の内容を学びました。

- ミッションコントロールとエージェントページを使って cloud agent のタスクを監視した。
- 実行中のセッションに指示を送り、機能追加を依頼した。

Copilot がアクセシビリティ機能を作成している間に、[Copilot が作成した pull request を改善する方法][next-lesson]を確認します。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
