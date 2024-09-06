# スケジュール情報の自動抽出アプリ

イベントの情報を簡単にGoogleカレンダーに追加することができるアプリです。  
テキストを選択して、このアプリにShareすると、スケジュール情報が抽出されてカレンダーへの登録ボタンが表示されます。

※ ポートフォリオ用にコードを公開しています。アプリは公開していません(審査や費用の課題があり準備中です)

## 画面イメージ(スクリーンショット)
① | ② | ③ | ④
-- | -- | -- | --
![Screenshot_20240906-144529](https://github.com/user-attachments/assets/08fe58de-52e7-4719-be3a-1ab42d610cd5) | ![Screenshot_20240906-144602](https://github.com/user-attachments/assets/a2a55675-88f9-4060-83d6-6772c6a2688f) | ![Screenshot_20240906-144612](https://github.com/user-attachments/assets/121cbe60-fc64-412e-94b3-b221a5e69fe8) | ![image](https://github.com/user-attachments/assets/ba61c638-3b17-4757-b239-9f2a96b2a9d6)

① WebサイトやSNSアプリ等で、スケジュール情報のテキストを選択してアプリに"共有"します  
② OpenAI の API を利用して、スケジュール情報の抽出や内容の要約をしています  
③ アプリ上にGoogleカレンダーへの登録ボタンが表示されます  
④ ボタンを押すと、Googleカレンダーアプリにスケジュール情報が登録されます

## 技術的な情報

- アプリの開発言語: Flutter ([フォルダ](https://github.com/izm51/shared_text_to_schedule/tree/main/app))
- サーバーの開発言語: TypeScript ([フォルダ](https://github.com/izm51/shared_text_to_schedule/tree/main/functions))
- クラウド: GCP (Cloud Functions, Secret Manager)
- 外部連携: OpenAI API
