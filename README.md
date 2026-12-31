# Badminton Apps

https://aohaus.github.io/Badminton/

バドミントン関連アプリの集約先です。旧 dechatgpt.com/Badminton/ と、アプリごとの個別リポジトリから移行しました。

| アプリ | URL | 移行元 | バージョン |
|---|---|---|---|
| PairPlay | [/Badminton/PairPlay/](https://aohaus.github.io/Badminton/PairPlay/) | aohaus/PairPlay | v1.6.0 |
| RallyScore | [/Badminton/RallyScore/](https://aohaus.github.io/Badminton/RallyScore/) | aohaus/RallyScore | v2.2.0 |
| ErrorZero | [/Badminton/ErrorZero/](https://aohaus.github.io/Badminton/ErrorZero/) | aohaus/ErrorZero | v1.6.0（前の安定版は `ErrorZero/v1.2.1.html`・`ErrorZero/v1.0.4.html`） |
| Shatomin | [/Badminton/Shatomin/](https://aohaus.github.io/Badminton/Shatomin/) | aohaus/Shatomin | v1.1.0 |
| TacticsLab | [/Badminton/TacticsLab/](https://aohaus.github.io/Badminton/TacticsLab/) | （新規） | v1.2.0（戦術14シナリオ＋スカウティング9問） |
| SmashTour | [/Badminton/SmashTour/](https://aohaus.github.io/Badminton/SmashTour/) | aohaus/Moku-ai の moku-badminton.html v0.10.11（コミット `1ee3634`） | v0.19.0（ダブルスのバドミントンゲーム。画面は英語） |

## 開発版

| アプリ | URL | 内容 |
|---|---|---|
| PairPlay | [/Badminton/PairPlay/dev.html](https://aohaus.github.io/Badminton/PairPlay/dev.html) | 次の開発用（現在は v1.6.0 と同じ内容） |
| ErrorZero | [/Badminton/ErrorZero/dev.html](https://aohaus.github.io/Badminton/ErrorZero/dev.html) | 次の開発用（現在は v1.6.0 と同じ内容） |
| ErrorZero | [/Badminton/ErrorZero/dev-v1.1.0.html](https://aohaus.github.io/Badminton/ErrorZero/dev-v1.1.0.html) | v1.1.0 の保存版（戻す場合はこれを dev.html にコピー。Git ではコミット `1264eef` の状態） |

開発版で確認できたら `dev.html` の内容を `index.html` に反映して安定版にします。

各アプリは 1 ファイル完結の HTML で、ビルドは不要です。旧バージョン（`v1.x.x.html` など）は移行元リポジトリに残しています。

## ポータルへの戻り方（各アプリ共通）

各アプリの画面レイアウトを崩さないよう、既存のヘッダーやメニューにポータル（`../`）へのリンクを置いています。

| アプリ | 戻り方 |
|---|---|
| PairPlay | 左上のシャトルのアイコン |
| RallyScore | 下中央の「⋯」→ 上のシャトルのアイコン（Home） |
| ErrorZero | タイトル左のアイコン、または「⋯」→「⌂ Badminton Apps」 |
| Shatomin | 左上のシャトルのアイコン |
| TacticsLab | 左上のシャトルのアイコン |
| SmashTour | ホーム画面（World Tour の地図）左上のシャトルのアイコン |

## 構成

```
index.html          ポータル
icons/              共通アイコン（旧 aohaus/Hub/icons）
icons/latest/       ポータルの The Latest カードの画像（各アプリの実際の画面）
ErrorZero/          ErrorZero
RallyScore/         RallyScore
PairPlay/           PairPlay（「Open in RallyScore」で ../RallyScore/ に対戦カードを渡す）
Shatomin/           Shatomin（docs/ にルール・FAQ・免責のメモ）
TacticsLab/         TacticsLab（単一HTML。Tailwind はファイル内にコンパイル済みで埋め込み）
SmashTour/          SmashTour（ダブルスのバドミントンゲーム。Canvas 2D、効果音は Web Audio で合成）
migration/          旧 URL に置く転送ページ（このサイト自体では使わない）
```

## ポータルの表示（2026-12-22〜）

- スマホ: 上部のバーとメニュー（≡）→ アイコン6つ → The Latest（1アプリ1枚の全幅パネル。横向きは2列）→ 灰色の更新履歴
- PC・iPad（幅700px以上かつ高さ500px以上、または幅1000px以上）: モノトーンのアイコンの横並び → The Latest → 灰色の更新履歴

どちらも同じ HTML を CSS で並べ替えています。ポータルの名前は「Badminton App」です。

アプリを更新したら、更新履歴に加えて The Latest のカード（`index.html` の `.cards`）も書き換えます。

ホームは English・日本語・Bahasa Melayu を右下のボタンで切り替えます（dechatgpt.com のトップページと同じ。選んだ言語は同じ `dechatgpt.lang` に保存するので、dechatgpt.com ではトップページとホームで共通です）。文はどれも `<span class="t" lang="en">…</span><span class="t" lang="ja">…</span><span class="t" lang="ms">…</span>` の3つを並べ、選んだものだけを表示します。スクリプトの文は `L.t(英語, 日本語, マレー語)` で書きます。**更新履歴やカードを足す時も3つの言語で書いてください**（どれかが欠けると、その言語では何も出ません）。まだ選んでいない時は、ブラウザの言語（日本語・マレー語、それ以外は英語）で開きます。カードは1アプリ1枚・新しい順で、機能の一覧ではなく更新の目的・背景・価値を書きます。

## SmashTour について

元は aohaus/Moku-ai の『Moku Badminton』（Moku Series のゲーム）。2026-12-04 にコピーし、ここからは Moku-ai 側とは別々に開発しています（こちらの変更は Moku-ai へは戻しません）。

Badminton Apps に合わせて変えたこと（v0.11.0）:

- 名前を SmashTour に（フォルダ `MokuBadminton/` → `SmashTour/`）
- Moku-ai の共通スクリプト（エラー報告・ログイン画面への転送・ログインとクラウドセーブ）を外した。プレイヤー名はいつも YOU
- パートナーをフクロウの Moku から人間の子どもに
- 「Home」の行き先をポータル（`../`）に
- 専用のアイコン `icons/smashtour-icon.svg`・`icons/smashtour-icon-180.png`（v0.11.1。青い地にスマッシュのシャトルとツアーの道すじ、SMASH の文字）
- 保存データのキーを Moku 版と分けた（下の「保存データ」）

## 移行時の変更点

- PairPlay: ルート絶対パスを相対パスに変更
  - `/RallyScore/index.html?...` → `../RallyScore/index.html?...`
  - `/RallyHub/icons/pairplay-icon-180.png` → `../icons/pairplay-icon-180.png`
  - ホームリンク `/`（dechatgpt Studio）→ `../`（Badminton Apps）
- RallyScore: `../Hub/icons/rallyscore-icon-180.png` → `../icons/rallyscore-icon-180.png`

## ErrorZero のデザイン

「⋯」メニューの Design で New（白・モノトーン。v1.6.0 からの初期設定）、Night（緑）、Day（青）を選べます。New の見た目はすべて CSS の `body.mono` の下にあり、Night と Day は v1.5.4 のままです。印刷と PDF はどのデザインでも同じです。選んだものは `errorzero_design_v1`（`new` / `classic`）と `errorzero_theme_v1`（`night` / `day`）に保存します。

## 保存データ（localStorage）

キー名は変更していません（`errorzero_*`, `rallyScore.settings.v1`, `dechatgpt.badminton.memory.v1` など）。
localStorage はドメイン単位のため、dechatgpt.com で保存したデータは github.io には引き継がれません。

### バックアップ（ホームの Back up / Open file）

全アプリの保存データを1つの JSON（`badminton-app-backup`）に書き出し、戻します。処理は `index.html` にあります。ErrorZero の書き出しファイル（`errorzero-backup`）も読めます。

- ファイルを開くと Merge（足す）か Restore（戻す）を選びます。どちらも ErrorZero の試合は足すだけで、今ある試合は消しません。TacticsLab は問題ごとに良いほうの星を残します
- Merge は設定をこの端末のままにします（複数の端末で使う時）。Restore は設定と途中の試合もファイルから取ります（機種変更の時）
- SmashTour の試合数や勝ち数は端末ごとの分を合計します。二重に数えないよう、端末の番号と他の端末の分を `portal.tourShares` に持ちます
- ある端末で消した ErrorZero の試合も、その試合が入ったファイルを開くと戻ります
- 最後の保存から7日たち、記録が増えていれば、アイコンの下にお知らせを出します
- 戻したあと、開いたままだったアプリの画面は自動で読み直します（`portal.restoredAt`。古い記録で上書きしないため）
- **アプリに新しい保存キーを足したら、`index.html` の `JSON_KEYS` / `TEXT_KEYS` にも足してください**
- 対象外: ErrorZero の更新前の自動バックアップ。PairPlay の組み合わせと Shatomin はブラウザに保存していません

SmashTour は `smashtour:progress` と `smashtour:settings`（いまの大会と、🎽 Style で選んだ見た目）に保存します。同じ aohaus.github.io にある Moku 版（`moku:moku-badminton:*`）とは分けていて、Moku 版の進み具合は引き継ぎません。

## 旧 URL の転送

- `migration/dechatgpt.com/` … dechatgpt.com の同じパスに置く転送ページ
- `migration/old-repos/<App>/index.html` … 旧リポジトリの `index.html` を置き換える転送ページ

どちらもクエリ文字列（`?source=PairPlay&...`）とハッシュを保ったまま新 URL に転送します。
