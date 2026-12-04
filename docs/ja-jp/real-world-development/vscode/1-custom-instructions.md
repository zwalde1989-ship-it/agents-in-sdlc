---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を扱うとき、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合、その情報にアクセスできるようにします。Copilot と特定のコンテキストを共有する方法はいくつかあります。その中心となるのが[指示ファイル][instruction-files]です。指示ファイルを使うと、コード生成のガイダンスを Copilot に伝えられます。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパス固有の指示ファイルを使って、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように渡されるかを確認する。
- 現在の指示を使ってフィルタリング用データスライスの最初の部分 (パブリッシャーヘルパー) を生成する。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加する。
- 同じプロンプトをもう一度実行し、生成コードに新しい標準が反映されることを確認する。
- 指示の更新とフィルタリング用データスライスを `main` にコミットし、次の演習で Copilot が更新済みのガイダンスを使えるようにする。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は確定的に動作しません。この演習では、指示の更新後に動作の傾向が変わることを確認します。出力が文字単位で完全に一致する必要はありません。

## 指示ファイル

### シナリオ

優れた開発組織と同様に、Tailspin Toys にも開発プラクティスのガイドラインと要件があります。内容は次のとおりです。

- データレイヤーには必ず単体テストを用意する。
- UI はダークモードで、現代的な印象にする。
- TSDoc のドキュメントコメントをコードに追加する。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加する。

指示ファイルを使うと、示されたプラクティスに沿ってタスクを進めるために必要な情報を Copilot に伝えられます。

### カスタム指示

カスタム指示を使うと、Copilot にコンテキストや設定を伝え、コーディングスタイルと要件を理解させられます。希望するコーディング規約、ライブラリ、コードに含めるコメントの種類を指定し、より適切な提案やコードスニペットを得られます。リポジトリ全体に適用する指示や、特定のファイル種類に対するタスクレベルのコンテキストを作成できます。

指示ファイルには2つの種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の指示ファイルです。使用する技術スタック、構築するものの概要、ベストプラクティスなど、Copilot へのほとんどのチャットや CLI リクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル種類向けに作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成や単体テストの追加といったタスクのガイドラインを記載できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には適用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。詳細は[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成に関する詳しい説明はこのワークショップの範囲外ですが、サンプルプロジェクトの例から代表的な方法を確認できます。基本的には、次の点を意識します。

- `copilot-instructions.md` には、構築するものの説明、プロジェクト構成、全体に適用するコーディング標準など、プロジェクトレベルのガイダンスを記載する。
- `*.instructions.md` ファイルには、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種類や特定のタスクに関する指示を記載する。
- 自然な言葉で、明確なガイダンスとコードの良い例・悪い例を示す。

指示ファイルの作り方は一つではありません。AI のほかの使い方と同様に、試しながらプロジェクトに合う方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルの一式を用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、多くのタスクに対応するファイルがあります。
>
> Copilot に指示ファイルを作成してもらうこともできます。利用する画面によって方法は異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。必要な場合は、該当するレッスンで手順を説明します。
>
> テンプレートや出発点を探す場合は、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いて確認しましょう。

1. `.github/copilot-instructions.md` を開きます。
2. **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションと、プロジェクトの簡単な説明を確認します。**Code standards** の下には、**GitHub Actions Workflows** に関する詳細なガイダンスがあります。これらの指示は Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro ファイル、Drizzle データレイヤー、テストなどに関する指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートを基準とする glob であることを確認します。ここでは、`**/*.test.ts` に一致する TypeScript のテストファイルなどが対象になります。
5. このプロジェクトの単体テスト作成に固有の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` などの指示ファイルと、プロジェクト内の既存ファイルへのリンクを確認します。大きな指示セットを小さく再利用可能なファイルに分け、コード生成時に参照する例を示せます。ここに記載されたパスはリポジトリのルートではなく、指示ファイルを基準としています。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、コード内ドキュメントについての要件はまだありません。次の手順で TSDoc コメントとファイルヘッダーコメントの規則を追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの設定は演習によって異なります。必要な場合は各手順で指定します。

カスタム指示の効果を確認するため、まず現在の指示ファイルを使ってプロンプトを送信します。その後、指示を更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習で開いたエディターのタブをすべて閉じ、Copilot に必要なコンテキストだけが渡るようにします。
2. Copilot がヘルパーの配置場所を把握できるよう、`src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェント選択ドロップダウンから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを更新します。多くの場合、ヘルパーファイルとテストが変更されます。
6. 提案されたヘルパーが、最初の引数に `db` クライアントを受け取り、型付きのパブリッシャー配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 提案されたコードには TSDoc のドキュメントコメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する場合があります。その場合も問題ありません。ここで確認するのは、指示を更新した後の一貫性の向上です。

## リポジトリの標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供するファイルです。リポジトリのコーディング標準を記載し、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27行目前後にある **Code formatting requirements** セクションを見つけます。コーディング標準が記載されていますが、コード内ドキュメントの規則はまだありません。
3. 既存の標準の直下に、ファイルヘッダーと TSDoc コメントを追加する次の Markdown を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、指示ファイルはリポジトリレベルの `.github/copilot-instructions.md` にも、特定の言語、ファイル種類、タスク向けの `*.instructions.md` にも作成できます。今回追加したドキュメントコメントの規則のような、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## プロンプトを再送信し、変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択し直し、Copilot が対象ファイルに注目できるようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで新しいプロジェクト標準に従うよう Copilot をガイドし、次の演習の土台となる実際のコードに適用しました。

## 指示とブランチをコミットする

指示ファイルもほかのアセットと同じようにソース管理します。変更をコミットしてリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、指示の更新とヘルパーの変更が反映されていることを確認します。

   ```bash
   git status
   ```

3. 指示の更新と、ヘルパーの基礎を作るために Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連ファイル (例: テスト) が表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の Issue と関連付けて pull request を作成します。手動で行う代わりに、GitHub ツールに接続済みの Copilot に依頼できます。Issue を検索し、Issue をクローズする PR を作成して、マージしてもらいましょう。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは、これが初めてです。プロジェクトテンプレートでは GitHub のツールがあらかじめワークスペースに接続されているため、追加設定は不要です。Copilot が初めてツールを使うとき、VS Code で GitHub へのサインインを求められる場合があります。案内に従ってください。次の演習では、この接続の仕組みである Model Context Protocol について学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選択されていることを確認します。
3. 指示ファイル更新の Issue を検索し、現在のブランチから PR を作成するよう Copilot に依頼します。PR には指示の更新と、フィルタリング作業のために追加したパブリッシャーヘルパーの両方を記載します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を検索して PR を作成します。
5. GitHub の操作を許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR が作成されたら、次のプロンプトで PR をマージし、ブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub の操作とシェルコマンドを許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。

これで GitHub Copilot のサポートを受けて pull request を作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する仕組みを確認しました。VS Code の Copilot Chat を使って、次の作業を行いました。

- **既存の**指示を使ってコード生成プロンプトを送り、Copilot の出力を確認した。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加した。
- 同じプロンプトを再送信し、提案されたコードに新しい標準が反映されることを確認した。
- 指示の更新とヘルパーの基礎をコミットし、`main` にプッシュして、次の演習で利用できるようにした。

次は、[agent mode][next-lesson] で指示を活用し、Copilot にコードベース全体の新機能を追加させます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://awesome-copilot.github.com/
