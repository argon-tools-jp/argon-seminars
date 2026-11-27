# セミナー・イベント公開サイトの更新手順（Claude向け）

公開URL: https://argon-tools-jp.github.io/argon-seminars/ （たまり場: `tamariba.html`）
LINE公式のリッチメニューから**お客様が開くページ**。日付・時刻・申込URLの間違いはそのままお客様に出る。

社内の人（長谷川さん・酒井さんなど）から「◯月◯日のイベントを追加して」「申込URLを変えて」のように頼まれたら、この手順で更新する。

## どのファイルを直すか

| 頼まれた内容 | ファイル |
|---|---|
| サロンのたまり場（各地域の交流会） | `tamariba.json` の `events` |
| たまり場のLINEオープンチャット | `tamariba.json` の `line_groups` |
| それ以外のセミナー・交流会・イベント | `seminars.json` の `seminars` |

たまり場は `tamariba.json` にだけ書く。トップページにも自動で並ぶので、`seminars.json` に同じものを書かない。

## 1件のイベントの書き方

```json
{
  "date": "2026-12-11",
  "start_time": "19:00",
  "end_time": "21:00",
  "location": "東京(新宿)",
  "title": "サロンオーナー限定 クリスマス交流会",
  "description": "説明文。\n改行は \\n で書く",
  "signup_url": "https://...",
  "signup_label": "詳細"
}
```

- 必須は `date`（`YYYY-MM-DD`）と `title`。ほかは無ければ書かない（空文字 `""` も入れない）。
- `start_time` / `end_time` は `HH:MM`（24時間）。
- 複数日にわたるイベントは `end_date` を足す。
- 申込ボタンの文字は `signup_label`（例: 「出欠入力」「詳細」「ビギナープランで参加」）。省略すると既定の文字になる。
- 申込URLが無いときは `signup_url` を書かず、`signup_note`（例: 「希望者はメッセージください」）を書く。
- 並び順は気にしなくてよい（表示時に日付順に並ぶ）。終わったイベントは自動で表示されなくなるので、消さなくてよい。

## 手順

1. `git pull` で最新にする。
2. 頼まれた内容を JSON に反映する。あわせて、直したファイルの `updated_at` を今日の日付（`YYYY-MM-DD`）にする。
3. 確認する:
   - `python3 -m json.tool seminars.json > /dev/null && python3 -m json.tool tamariba.json > /dev/null`（カンマ抜けなどがあるとサイト全体が表示されなくなる）
   - 日付と曜日が合っているか（頼んだ人が「12/12(土)」のように曜日を書いていたら、その日付の曜日と一致するか確かめる。合わなければ反映せず聞き返す）
   - 申込URLは、頼んだ人が送ったものをそのまま使う（推測で補わない）
4. **公開する前に**、追加・変更するイベントを「日付(曜日)・時刻・場所・タイトル・申込URL」の形で一覧にして見せ、OKをもらう。
5. OKが出たら commit して `git push origin main`。GitHub Pages が1〜2分で反映する。
6. 公開URLを開き、追加したイベントが出ているか確かめて、結果とURLを伝える。

## 年が変わるとき

`seminars.json` の `month` は年（例: `"2026"`）。たまり場は `tamariba.json` の `events` のうち、この年で始まる日付だけがトップページに並ぶ。翌年のたまり場を入れたら、`month` と `tamariba.json` の `year` を翌年にするか、頼んだ人に確認する。

## やらないこと

- `app.js` / `tamariba.js` / `index.html` / `styles.css` の変更（見た目や表示の仕組みを変えるときは長谷川さんに確認）。
- お客様向けの文章に社内の事情や個人名（参加者名など）を書くこと。
- 料金を書くときは税込の総額で書く（「税抜」「＋税」だけの表示はしない）。
