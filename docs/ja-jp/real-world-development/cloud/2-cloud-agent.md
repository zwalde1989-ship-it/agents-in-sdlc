---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなど、さまざまな課題があります。GitHub Copilot の cloud agent は、コードの更新や機能の追加といったタスクを自律的に実行できます。エージェントは作業を終えると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を委任し、開発プロセスを加速させることで、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- Issue の範囲を明確に定義することの重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを開発した委託先がドキュメントを適切に整備しておらず、実際にはほとんど存在しません。まず、アプリケーションのエクスポートされたすべての関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーのほかのタイトルを「関連ゲーム」として表示し、閲覧を続けられるようにします。洗練された実装はまだ必要なく、UX の受け入れテストに使えるものを求めています。この作業は現在ブロックされていますが、より優先度の高い Issue がほかにあります。

どちらも優先度が下がりやすいタスクの例で、Copilot cloud agent に任せるのに適しています。cloud agent は非同期に作業できるため、開発者は別のタスクに集中し、後から Copilot の作業をレビューできます。

## GitHub Copilot cloud agent とは

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。人間の開発者に仕事を依頼する場合と同じように、[GitHub Issue を Copilot に割り当てる][assign-issue]方法などがあります。割り当てられると、Copilot は進捗を追跡するドラフト pull request を作成し、環境をセットアップしてタスクに着手します。実行中でも完了後でも Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## 範囲を適切に定めた指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく調べると複雑さが明らかになります。[Copilot cloud agent に依頼するタスクの範囲を明確に定めてください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整しましょう。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示とその働きを確認しました。カスタム指示の演習をすでに行った場合は、`.github/copilot-instructions.md` が機能することを確認しています。まだの場合は、このタイミングで簡単に見ておきましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに用意された指示ファイルを読み取り専用で確認すると、後からその影響を判断しやすくなります。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc ドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` frontmatter が `**/*.test.ts` ファイルに指示を適用することを確認します。

次のセクションで **Code lacks documentation** Issue を cloud agent に割り当てると、指示ファイルから読み込んだ TSDoc コメント、TypeScript の規約、コメントヘッダーが pull request に反映されます。後の演習で PR をレビューする際にもう一度確認します。

## Copilot cloud agent の開発環境をセットアップする

コードの作成には、通常、環境の準備とスクリプトの実行が必要です。これは人間が作業する場合も同じです。SWE と同様にタスクを実行する Copilot に仕事を割り当てるときも、環境の準備が必要です。

cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係をインストールできます。学習しやすいよう、ラボでは事前に設定されています。単一の Astro アプリ用に、Node.js、プロジェクトの依存関係、E2E テスト用のブラウザーバイナリ、マイグレーションとシードが済んだ SQLite データベースを Copilot が利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順*に必要な最小限の権限を設定します。Copilot の操作には専用のトークンが付与されます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。ここでクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL)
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

      # ビルドとテストでデータを使えるよう、ローカルの SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じように見えますが、いくつか重要な点があります。

- `copilot-setup-steps` という単一のジョブがあります。このジョブは Copilot が pull request の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。リポジトリの **Actions** タブからワークフローを手動実行し、Copilot の実行を待たずに正しく動くかテストできます。

## ドキュメントを追加する

ドキュメントが重要なのは誰もが理解していますが、多くのプロジェクトでは情報が古かったり、まったくなかったりします。こうした技術的負債は対処されないままになり、開発の生産性を落とし、コードベースの保守や新しい開発者の参加を難しくします。ドキュメント作成は Copilot が得意とする作業なので、Copilot cloud agent に任せるのに適した Issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で内容を確認します。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく生成された pull request (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のような名前になります。PR が一覧にない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が ToDo リストを作成します。

> [!NOTE]
> Copilot の ToDo リストが PR に表示されるまで数分かかることがあります。Copilot は環境を構築し、前述のワークフローを実行して、プロジェクトを分析し、問題への最適な対処方法を検討しています。

13. リストと、Copilot が実行する予定のタスクを確認します。
14. pull request のタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッション表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ウィンドウの更新が必要な場合があります。

16. ライブセッションをスクロールし、Copilot がどのように問題を解決するかを確認します。コードを調査して状態を理解する方法、考えて適切な計画を決める様子、コードの作成まで確認できます。

完了まで数分かかることがあります。Copilot cloud agent の主な目的は、作業を非同期で実行し、開発者がほかのタスクに集中できるようにすることです。この機能を活用するため、もう一つタスクを割り当ててから、アプリに機能を追加するコードの作成に取りかかります。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分担できることです。デザインチーム向けに関連ゲームのセクションを追加するのに時間がかからないとしても、その時間をほかの作業に使えます。Copilot cloud agent に任せましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、Issue の最初のコメントに 👀 が表示され、Copilot が作業中であることが分かります。

![目の絵文字で Copilot が Issue の作業中であることを示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼に取り組み始めました。Copilot cloud agent は SWE と同じように作業するため、常に監視する必要はなく、完了後にレビューすればよいのです。次は、カスタムエージェントを作成して使う方法を見ていきましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に Issue を割り当てると、非同期でタスクを実行できます。技術的負債への対処、新機能の作成、別のフレームワークからのコード移行などに利用できます。

次の内容を確認しました。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- Issue の範囲を明確に定義することの重要性を理解する。
- Issue を Copilot に割り当てる。

cloud agent がバックグラウンドで作業している間に、カスタムエージェントの作成と使用に取り組みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで学んだカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
