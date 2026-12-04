# OTP Off-Role Insights

League of Legends のデータを使った、オフレーンで何をピックするか調べる静的 Web アプリです。上位帯でメインチャンピオンを決めたプレイヤーが、他レーンに配属されたときによく使うチャンピオンを統計で見られます。試合の収集は公式の Riot Games API と Data Dragon に限り、閲覧は事前に作った JSON だけを読みます。動かし方と仕組みはこの README にまとめています。

**公開中:** https://a-a81.github.io/otp-off-role-insights/

例: 「Support の Blitzcrank を主に使う上位プレイヤーは、MID に配属されたとき Lissandra をよく使う」

詳しい仕様は [SPEC.md](SPEC.md) にあります。

## 作ったもの（このリポジトリ）

- **検索サイト** — リージョン・メインレーン・集計対象（メイン / OTP）・チャンピオンを選び、他レーンのピック率を表示（GitHub Pages）
- **夜間バッチ** — 上位ソロキューの試合を集め、プレイヤーごとにメインレーン・メインチャンピオンを判定して集計 JSON を書き出す

あわせて、閲覧と収集の分離、しきい値変更後の再集計（`--rebuild-only`）、プレイヤー単位の途中再開、リージョン合計（`--combine`）、チャンピオン名の表記ゆれに強い検索などがあります。

## 使っている技術

- Python 3.10+（収集スクリプトは標準ライブラリのみ）
- 静的 HTML / JavaScript / CSS（`index.html` / `result.html`）
- Riot Games API、Data Dragon
- GitHub Pages（公開）
- JSON（`data/` 配下の集計結果）

## 使い方（閲覧）

1. [デモサイト](https://a-a81.github.io/otp-off-role-insights/) を開く
2. リージョン・メインレーン・集計対象（メイン / OTP）・チャンピオンを選んで検索する
3. 結果ページで、その他のレーンでのピック率を見る（集計対象は結果ページでも切り替えられる）

手元で見る場合は、このフォルダで静的サーバーを立ててください（`file://` だと JSON が読めないことがあります）。

```bash
python -m http.server 8000
```

ブラウザで `http://localhost:8000/` を開きます。

## 仕組み

```mermaid
flowchart LR
    riot["Riot API"] --> nightly["夜間バッチ<br>run_nightly.py"]
    nightly --> collect["collect_otp.py<br>収集・判定・集計"]
    collect --> json["data/.../main|otp/..."]
    index["index.html<br>条件を選ぶ"] --> result["result.html"]
    json --> result
    result --> user["閲覧者"]
```

夜間に上位ソロキュー（JP はマスター以上、KR / NA はグランドマスター以上）を集め、集計 JSON だけを公開します。画面は静的ファイルのみで、閲覧時に Riot API は叩きません。

1. `collect_otp.py` がレート帯のプレイヤー一覧と試合を取り、プレイヤーごとにメインレーンとメインチャンピオンを判定する
2. メインレーン以外の試合を「他レーン」として集計し、`data/<region>/main|otp/champions/<id>.json` に書く
3. 検索画面で選んだ条件で結果ページが、その JSON の `byMainLane` を読んで表示する（例: Support Blitzcrank → MID のピック）

集計対象は 2 種類あり、別々のフォルダに出します。

| 集計 | 意味 | メインレーンでの使用率 | 出力 |
|---|---|---|---|
| メイン | そのチャンピオンをよく使う人 | 30% 以上 | `data/<region>/main/` |
| OTP | ほぼそのチャンピオンしか使わない人 | 75% 以上 | `data/<region>/otp/` |

「JP+KR+NA 合計」は各リージョンの保存データから `--combine` で作ります（API は追加で叩きません）。

## データ収集（自分で回す場合）

必要なもの:

- Python 3.10+（標準ライブラリのみ）
- [Riot Developer](https://developer.riotgames.com/) の API キー

```bash
# Windows（PowerShell）
$env:RIOT_API_KEY = "RGAPI-..."

# 動作確認（API なし）
python collect_otp.py --self-test

# 少人数だけ試す
python collect_otp.py --region JP --limit 20

# しきい値だけ変えて再集計（API なし）
python collect_otp.py --rebuild-only --otp-rate 0.7

# 各リージョンの合計（data/all/）を作る
python collect_otp.py --combine
```

よく使う指定: `--region` / `--limit` / `--main-rate` / `--otp-rate` / `--rebuild-only` / `--combine`。  
全部のオプションと、毎日の更新（`--refresh` / `--max-age-hours`）の意味は [SPEC.md](SPEC.md) を見てください。

JP と KR は試合 API がどちらも `asia` なので、同時に動かさず順番に実行してください。NA（`americas`）は並行して構いません。

### 夜間バッチ

毎日まとめて回すときは `run_nightly.py` を使います。チャンピオン名の更新 → リージョンごとの収集 → `--combine` →（任意で）GitHub への push までまとめて行います。

1. `nightly.example.json` を `nightly.local.json` にコピーする（Git 管理外）
2. `riotApiKey` などを書く
3. 実行:

```bash
python run_nightly.py
```

Windows のタスクスケジューラ登録例:

```powershell
.\register_nightly_task.ps1
```

`gitPush: true` にすると、公開用 JSON を commit / push できます。PUUID を含む `players/` やキャッシュは `.gitignore` 済みです。

## 構成

```
collect_otp.py              収集・判定・集計
run_nightly.py              夜間処理のオーケストレーション
update_champion_names.py    Data Dragon からチャンピオン名を更新
nightly.example.json        夜間設定の見本（これをコピーして使う）
register_nightly_task.ps1   Windows タスクスケジューラ登録
index.html / result.html    検索画面・結果画面
i18n.js / champions.js      文言・表示ヘルパー
style.css
data/                       公開用 JSON（players / cache は非公開）
SPEC.md                     仕様書
```

## 注意

OTP Off-Role Insights isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

API の利用は [Riot Developer の規約](https://developer.riotgames.com/policies/general)に従ってください。開発用・個人用キーはレート制限が厳しいので、本番キー（Production Key）を取るまでは `--limit` や `--tiers` で範囲を絞ることを推奨します。本番キーが取れたら上限に合わせて間隔を短くし、KR / NA もマスターまで広げる想定です。