TFT Set 19 構成データベース
ライブ版・Patch 19.1（2026/12/03確認）

■ 更新のしかた
GitHub Actions の「Update TFT Set 19 site data」は毎週日曜 09:00（日本時間）に実行されます。すぐに更新する場合は GitHub リポジトリの Actions → Update TFT Set 19 site data → Run workflow を選びます。
統計や候補に変更があれば GitHub Actions が main にコミットし、Vercel が自動で再公開します。変化がなければ新しいコミットは作られません。

■ 今回のライブデータ
・TFT Ninja：Patch 19.1、Silver+、直近1日の平均順位・1位率・Pick率。構成名が一致したものだけ更新します。
・PivotTFT：全ランクの12/1〜12/2統計を一部構成と新着候補に使用。サンプルゲーム数と集計期間を表示します。
・オーグメント：MetaTFTのSet 19ライブ・Patch 19.1ティアリストを確認し、詳細画面に日本語の最優先候補を1種類表示します。レディアント、アーティファクト、紋章はMetaTFTのSet 19アイテム統計をもとに、キャリー／タンク別の代替候補を表示します。
・構成候補：TFT Ninjaの統計とPivotTFTの公開ガイドから未登録候補を探します。候補はガイド、配置、アイテム、オーグメントを照合するまで確定構成には追加しません。
・X：API連携なしの手動確認です。今回の直近72時間で現行ライブの構成を根拠付きで説明する投稿は確認できませんでした。
・YouTube：今回手動確認し、ライブ環境の構成として確認できた投稿はありません。自動検索は YOUTUBE_API_KEY が登録された場合に動きます。
・Notion：記事メタデータ取得は任意です。接続されていない場合、構成候補と統計の更新は続きます。

平均順位・1位率・Top4率・Pick率は情報源、集計期間、ランク帯、母数が異なります。別サイトの数値を直接比較せず、各カードの出典と期間を合わせて確認してください。PBE期の数値はライブデータとして再利用しません。

この処理はChatGPT/OpenAIのトークンやAPIキーを使いません。GitHub Actionsの無料枠と、設定済みの場合はYouTube Data APIの割当を使います。YouTube APIキーがない場合は、SNS欄の自動更新は行われません。

■ 任意の連携設定
YouTubeの自動検索：GitHub → Settings → Secrets and variables → Actions → New repository secret に YOUTUBE_API_KEY を登録します。キーはリポジトリ内のファイルやチャットに記載しないでください。
Notion記事メタデータ：Notionの読み取り専用連携をデータベースに接続し、NOTION_API_KEY を GitHub Secrets に登録します。必要な場合のみ NOTION_DATABASE_ID を Actions Variables に登録します。本文は自動取得せず、記事名・URL・投稿日・投稿者・パッチ名だけを扱います。

■ 情報源
TFT Ninjaライブ統計: https://tft.ninja/comps?e=live
PivotTFT構成ガイド: https://www.pivottft.com/comps/
PivotTFT統計: https://www.pivottft.com/stats/
MetaTFT Set 19オーグメント: https://www.metatft.com/augments?set=19
MetaTFT Artifact: https://www.metatft.com/items/artifact?set=19
MetaTFT Radiant: https://www.metatft.com/items/radiant?set=19
MetaTFT Emblem: https://www.metatft.com/items/emblem?set=19
TFTAcademy Set 19: https://tftacademy.com/tierlist/comps/set19
MetaTFT構成一覧: https://www.metatft.com/comps
NotionのSet 19翻訳まとめ（優先確認先）: https://busy-ziconium-740.notion.site/1d3859a65b0a80f8adc3c0378eb3b007?v=41a859a65b0a80af8014000c747530dd&p=41b859a65b0a80199190d863429bdd52&pm=s

Notionページはこの確認時にブラウザー用の取得手段から開けなかったため、今回の構成更新ではその内容を根拠にしていません。次回はアクセス可能かを確認し、ライブガイドとして一致する場合に反映します。

■ 配置・ガイド
一覧の配置は盤面候補に基づく初期案です。対戦相手の位置、オーグメント、アイテム、チャンピオン解放条件を見て試合中に調整してください。オーグメントと構成条件はライブ情報に照合し、明確な根拠がない場合はゲーム内表示を優先します。
