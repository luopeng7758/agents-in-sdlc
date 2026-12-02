---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要がある場合、そのガイダンスを Copilot が利用できるようにします。[指示ファイル][instruction-files]では、求めるコードの内容だけでなく、コードの構成方法も指定できます。フィルター機能を実装したので、Copilot が使用した指示を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリの指示とパス固有の指示ファイルがエージェントに適用される方法を確認します。
- コーディング標準に従うよう、指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

ほかの開発会社と同様に、Tailspin Toys には開発方法に関するガイドラインと要件があります。具体的には次のとおりです。

- コメントでは、コードを言い換えるのではなく、意図や自明ではない判断を説明します。
- `db/` と `src/lib/` にあるエクスポート関数では、目的、パラメーター、戻り値を TSDoc/JSDoc で記述します。該当する場合は、注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントでは `Props` コントラクトを記述し、関連コードが変更されたときにコメントも更新します。
- 既存のフォーマットと lint のガイダンスを維持します。

指示ファイルを使い、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に提供します。

## 指示ファイル

カスタム指示を使うと、Copilot がコーディング スタイルや要件を理解するためのコンテキストや好みを指定できます。リポジトリ全体または特定の種類のファイルに対して、コーディング規約、ライブラリ、好みのコメント形式を指定できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリへの **すべての** リクエストとともに Copilot に送信される単一ファイルです。多くのリクエストに関連するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイルの種類、タスクに関するガイドラインを記載します。

> [!NOTE]
> その他の指示形式とサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトには、すでに複数の指示ファイルが含まれています。変更を加える前に、既存ファイルを確認して効果を見てみましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. ファイルを確認し、プロジェクトの簡単な説明とコーディング ガイダンスに注目します。この指示は、このリポジトリでの Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開いてファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があることに注目してください。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、指示を適用するファイルを決める glob パターンです。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存のプロジェクト ファイルへのリンクを確認します。これにより、大きな指示セットを小さく再利用可能なファイルに分割し、参考例にリンクできます。

## チームのガイダンスに合わせて指示ファイルを更新する

既存のファイルは出発点として適切ですが、まだ不足があります。新しく生成する TypeScript に TSDoc コメントを追加するよう、メインの `copilot-instructions.md` を変更します。

1. `.github/copilot-instructions.md` で、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 次の項目をリストの最後に追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。更新したガイダンスを保存したら、フィルターの会話を終了して再開します。これにより、機能のコンテキストを保ったまま Copilot に新しいガイダンスを読み込ませることができます。

1. フィルターの会話が開いている場合は、`/exit` を入力して閉じます。Copilot は会話を自動的に保存します。
2. リポジトリのルートから `game-filters-cli` ブランチで、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルターの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスをコードに適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントを確認し、コードを正確に説明していることを確かめます。

## まとめと次のステップ

Copilot CLI がコンテキストを取得する方法を確認し、機能に新しい標準を適用しました。具体的には、次のことを行いました。

- リポジトリの指示とパス固有の指示ファイルがエージェントに適用される方法を確認しました。
- コーディング標準に従うよう、指示ファイルを更新しました。
- 指示ファイルがコードに与える影響を確認しました。

次は、lint とテストを一貫して実行できるよう、再利用可能な品質チェックのスキルを[カスタマイズして実行します][next-lesson]。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot: 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
