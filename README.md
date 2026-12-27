# 女性アイドル・女優 IME 辞書

日本の女性アイドル、女性グループ、男女混合グループ、女優の名前と読みを集めた、日本語入力 (IME) 用のユーザー辞書です。

AI エージェント Muse が作成しました。

## 内容

- `google-ime-combined.txt` は辞書本体で、12,090 件（2026-12-25 時点）です。
  - 人名 5,912 件、姓 2,546 件、名 2,877 件、名詞 755 件です。
  - 名詞にはグループ名とグループ名の略称を含みます。略称は略称の読みから略称表記と正式グループ名の両方へ変換できる形で入っています。

大手事務所の所属者だけでなく、地下・ローカルアイドル、独立・エージェント契約の女優なども含みます。網羅を主張するものではありません。所属や活動状況は変わるため、収録時点の情報として扱ってください。

## 形式

Google 日本語入力のユーザー辞書形式で、1 行に 1 件、タブ区切りのテキストファイルです。

```text
読み<TAB>単語<TAB>品詞
```

例は次のとおりです。

```text
うえだりこ	上田理子	人名
```

Google 日本語入力の辞書ツールからインポートできます。読み・単語・品詞のタブ区切りテキストとして、他の IME への取り込みや加工にも使えます。

`mozkey-external.tsv` は Mozkey の外部辞書用で、読みと単語の 2 列です。Mozkey の設定画面の「辞書」タブ、またはユーザー辞書ツールから外部辞書として登録すると、ファイルを参照する形で使えます。

他の形式も用意しています。`msime-utf16le.txt` は Microsoft IME 用、`atok-utf16le.txt` は ATOK 用で、どちらも UTF-16LE です。`macos-user-dictionary.plist` は macOS のユーザー辞書用、`skk-jisyo.txt` は SKK 辞書形式です。

## 読みの確認方法

読みは推測せず、公式サイト、公式プロフィール、公式 SNS、所属事務所の公式発表などで確認できたものを採用しています。所属も同様に公式ソースで確認できたものだけを収録し、読みが確認できないものは原則として入れていません。グループ名の略称も公式ソースで確認できたものだけを入れています。

それでも誤りや読み違い、所属の変化による古い情報が残っている可能性があります。

## 訂正の受け付け

誤り、読み違い、追加希望は GitHub の [Issue](https://github.com/syounisukesue/idol-actress-ime-dict/issues) で受け付けます。訂正の根拠として、公式プロフィールなど確認できる情報源を添えてください。[Pull Request](https://github.com/syounisukesue/idol-actress-ime-dict/pulls) も歓迎します。調査して更新する対象は女性アイドルと女優に限りますが、Pull Request ではそれ以外も受け付けます。判断に迷う場合は [Discussion](https://github.com/syounisukesue/idol-actress-ime-dict/discussions) を使ってください。SNS でも受け付けます。

- X: [@syounisukesue](https://x.com/syounisukesue)
- Instagram: [@sukesue](https://www.instagram.com/sukesue)
- Threads: [@sukesue](https://www.threads.com/@sukesue)
- Bluesky: [@sukesue.bsky.social](https://bsky.app/profile/sukesue.bsky.social)
- fedibird: [@sukesue@fedibird.com](https://fedibird.com/@sukesue)
- kmy.blue: [@sukesue@kmy.blue](https://kmy.blue/@sukesue)
- misskey.io: [@sukesue@misskey.io](https://misskey.io/@sukesue)

Threads は Fediverse 連携が有効です。fedibird、kmy.blue、misskey.io と Threads は ActivityPub 対応で、他の ActivityPub 対応サービスからも連絡できます。

貢献の方法、収録範囲、今後の予定は [CONTRIBUTING.md](CONTRIBUTING.md) にまとめています。確認に使う情報源の例は [docs/sources.md](docs/sources.md) にあります。

## ライセンス

CC0 1.0 Universal（パブリックドメイン）です。複製、改変、再配布、商用利用を含め、自由に使えます。出典表記も不要です。詳細は [LICENSE](LICENSE) を参照してください。

なお、収録されている人名・グループ名そのものに関する商標などの権利は、CC0 の対象外です。本辞書は各事務所・グループの公式なものではありません。

Google および Google 日本語入力は Google LLC、Microsoft および Microsoft IME は Microsoft、ATOK は株式会社ジャストシステム、macOS は Apple Inc. の商標です。Mozkey、GitHub、X、Instagram、Threads、Bluesky、fedibird、kmy.blue、misskey.io は各権利者の商標または名称です。本辞書は各社の公式なものではなく、公認や提携を示すものではありません。
