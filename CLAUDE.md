# 生涯学習新聞

生涯学習分野のデジタル新聞。静的HTMLのみで構成され、GitHub Pagesで公開している。

- 公開URL: https://djtobby.github.io/shogai-gakushu-shimbun/
- リポジトリ: DJTOBBY/shogai-gakushu-shimbun
- 姉妹紙: [手芸新聞](https://djtobby.github.io/shugei-shimbun/)（DJTOBBY/shugei-shimbun）— 本紙は手芸新聞と同じ構造・同じ発行手順

## 立て付け（最重要・毎号確認すること）

本紙は、**一般財団法人日本生涯学習協議会の理事長である山仲元が、個人として試作しているデジタル新聞**である。協議会の公式刊行物ではない。

この立て付けを守るため、以下を毎号必ず維持する。

- 奥付（12面）・`index.html`・`backnumbers.html`・`archive.html` の4箇所に「協議会の公式刊行物ではない」旨の免責文を残す
- 紙面の意見は編集部・編集長個人のものであり、協議会の見解を代表しないと明記する
- 発行人名は「山仲　元」。編集長コラムは「編集長　山仲　元」名義

### 署名コラムの文責（2026年12月11日に運用を改めた）

第11号（2026年12月4日号）から、2面の署名コラム4本はClaudeが執筆し、プレーンテキストで納品したうえで
紙面化する体制になった。根拠は2026年12月4日付の「コラム制作・編集方針 引き継ぎ書」
（`docs/chief-editor/handover-2026-12-04.md`）。

**ただし実名の媒体であり、文責は山仲元本人にある。** 体制が変わってもここは変わらない。
以下を毎号守ること。

1. **公開前に、署名コラムに本人が目を通す機会を必ず作る。** 「公開しました」で報告を終わらせない
2. とくに理事長コラム「認定のその先へ」は協議会の肩書きを冠するため、**この確認を省略しない**
3. 本人から修正の指示が出たら、その言葉を優先する
4. 行っていない取材、していない経験、確認できない経歴を、事実のように書かない

第10号までは「AIが起草したら本人の言葉に差し替えることを必ず提案する」という運用だった
（第3号では実際に差し替えている。コミット `84f8d79`）。引き継ぎ書と矛盾していたため、
2026年12月11日に上記へ寄せた。**差し替えの提案は不要になったが、公開前の確認は残す。**

### 理事長コラム「認定のその先へ」の扱い（第5号から連載開始）

このコラムだけは署名が「一般財団法人 日本生涯学習協議会　理事長　山仲　元」と、**協議会の肩書きを冠する**。
内容も認定制度・講師育成という協議会の事業に直結するため、読者が「協議会の方針発表」と誤読しうる。

**2026年9月14日、ユーザーの判断で「個人の考察として扱い、免責を厚く付ける」方針が確定した。**
以下を毎回必ず守ること。

1. コラム本文の冒頭に `<p class="opinion-flag">` で次の免責を置く
   > 本欄は筆者個人の見解であり、事実報道ではありません。筆者は一般財団法人日本生涯学習協議会の理事長を務めていますが、本稿は同協議会の公式見解ではなく、また本紙は同協議会の刊行物でもありません。
2. `articles[]` の `editorNote` にも同じ趣旨を書く
3. 12面「本紙について」に、理事長コラムについても同様である旨の一文を残す

**この方針を勝手に緩めないこと。** 将来ユーザーが「協議会の方針として出す」と判断を変えた場合のみ、
免責を弱める（その際はこの記述も更新する）。

### 連載の構成（第5号時点）

| 連載 | 掲載面 | 署名 | 備考 |
|---|---|---|---|
| 編集長コラム「学びの周辺」 | 2面 | 編集長　山仲　元 | 第6回まで発行済み |
| 理事長コラム「認定のその先へ」 | 2面 | 協議会 理事長　山仲　元 | 第5号で創刊。免責は上記 |
| 世界の学びを読む | 10面 | 編集部 | 第5号で創刊。海外の教育動向 |
| 学びの現在地 | 10面 | 生成AI | 随時。第5号は休載 |

**連載の回次は必ず `archive.html` か過去号で確認してから振ること。** ユーザーから受け取る原稿には
前回と同じ回次が書かれていることがある（実際に第4号・第5号で連続して起きた）。既刊と重複する場合は
次の番号に繰り上げ、その旨を報告する。

## ファイル構成

```
index.html          トップページ（最新号カード＋本紙紹介＋RSS購読案内）
backnumbers.html    号一覧
archive.html        記事横断検索＋編集長コラム連載一覧（各号のarticles配列を抽出したJSONを埋め込む）
feed.xml            RSS
sitemap.xml         サイトマップ
robots.txt          / manifest.json
issues/YYYY-MM-DD.html   各号の本体（1ファイル完結。全12面）
icons/              favicon.ico, apple-touch-icon.png, icon-192.png, icon-512.png, icon-master.png
og/YYYY-MM-DD.png   各号のOGP画像（1200×630）
notes/              ネタ帳・取材メモ（紙面ではない内部メモ）
```

## 新号を発行する手順

### ステップ0（最重要）：着手前に必ず `git fetch` する

**新号を1文字でも書き始める前に、これを実行すること。**

```bash
git fetch -q origin
git log --oneline HEAD..origin/main     # リモートにある未取得のコミット
ls issues/                              # 発行済みの号
date "+%Y-%m-%d"                        # 今日の日付
```

`HEAD..origin/main` に差分があれば、**先に `git merge --ff-only origin/main` で取り込む**。
そのうえで `issues/` を見て、**作ろうとしている日付の号がすでに存在しないか**を確かめる。

**2026年8月16日、これを怠って実際に事故が起きた。** ローカルが古いまま新号を書き始め、
全12面を書き上げてからpushしようとして、同じ日付・同じ1面トップの号がすでに公開済みだと
判明した（別のセッションが数時間前に発行していた）。数時間分の作業が丸ごと重複になった。

同じ日にもう一つ、`git fetch` をしていれば防げた別の事故も起きている。CLAUDE.mdをpushしようと
したところ、リモートに10日分の「ネタ帳更新」コミットが溜まっていてpushが弾かれた。

**リモートが先に進んでいた場合、絶対に force push しないこと。** 公開済みの号が消える。
自分の作業をブランチに退避（`git branch backup/作業名`）してから `git reset --hard origin/main`
で合わせ、その後どう統合するかをユーザーに確認する。

### 7点セット

**この7つを全て更新すること。1つでも漏れるとリンク切れや情報の不整合になる。**

1. **`issues/YYYY-MM-DD.html`** — 前号をコピーし、全12面・`articles[]`配列・`renderHeadlineBand()`のitems・`ISSUE_DATE`・`ISSUE_FEATURE`・情報取得日を新規内容に書き換える。**使い回しは厳禁**
2. **`index.html`** — `.latest-callout` 内の号数・日付・見出し・リンク先・`og:image`
3. **`backnumbers.html`** — `<ul class="issue-list">` の先頭に新しい `<li>` を追加。`og:image` も更新
4. **`feed.xml`** — `<item>` を先頭に追加
5. **`archive.html`** — 新号のarticles配列を抽出してJSONデータに追記（下記コマンド参照）。`og:image` も更新
6. **`sitemap.xml`** — 新号のURLを追加（`lastmod`は発行日）
7. **`og/YYYY-MM-DD.png`** — 新号1面のOGP画像。**2026年12月11日から、pushすればGitHub Actionsが自動生成する**（下記参照）。手元で作ってpushした場合は、そちらが優先され上書きされない

### archive.html 用のデータ抽出

```bash
node -e "
const fs=require('fs');
const html=fs.readFileSync('issues/YYYY-MM-DD.html','utf8');
const arr=new Function('return '+html.match(/const articles = (\[[\s\S]*?\n  \];)/)[1].replace(/;\$/,''))();
const out=arr.filter(a=>a.articleType!=='SHORTS').map(a=>({
  issueDate:'YYYY-MM-DD', issueLabel:'第N号', id:a.id, articleType:a.articleType,
  title:a.title, subtitle:a.subtitle||null, lead:a.lead, category:a.category, tags:a.tags,
  publishedAt:a.publishedAt
}));
console.log(JSON.stringify(out));
"
```
出力を `archive.html` の `const articles = [...]` の**末尾に追記**する（既存データは消さない）。

### OGP画像の生成（2026年12月11日からGitHub Actionsが自動で行う）

**通常は何もしなくてよい。** `issues/YYYY-MM-DD.html` を追加して push すると、
`.github/workflows/generate-og.yml` が1面を 1200×630 で撮影し、`og/` に commit する。

- **既に `og/YYYY-MM-DD.png` がある号は撮り直さない。** 手元で作ってpushした画像は上書きされない
- 撮り直したいとき: Actions の「OGP画像の生成」から `issue=YYYY-MM-DD`、`force=true` で実行
- 画像だけ見て確認したいとき: さらに `dry_run=true`。commitせず、成果物（og-images）に画像が残る
- PNGが無い号をまとめて生成したいとき: `issue=missing`
- ランナーにはヒラギノが無いため Noto でレンダリングされる。**明朝・ゴシックの区別は保たれるが、
  ヒラギノとは字幅がわずかに違い、行位置が数ピクセルずれる。** 内容・レイアウト・折り返しは一致する

#### 手元で作りたい場合（従来の手順）

```bash
# 1. toolbarを隠した一時ファイルを作る
python3 -c "
s=open('issues/YYYY-MM-DD.html').read()
s=s.replace('<div class=\"toolbar no-print\">', '<div class=\"toolbar no-print\" style=\"display:none\">',1)
open('/tmp/og-src.html','w').write(s)"

# 2. 撮影（--user-data-dir は必須。省略するとユーザーの通常のChromeに干渉する）
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless \
  --user-data-dir=/tmp/chrome-isolated --disable-gpu \
  --screenshot="og/YYYY-MM-DD.png" --window-size=1200,630 --hide-scrollbars \
  --virtual-time-budget=3000 "file:///tmp/og-src.html"
```

**`--user-data-dir` を必ず付けること。** 2026年8月5日、これを省略して起動した結果、
ユーザーの通常のChromeで印刷ダイアログが繰り返し開くという副作用が起きた。

## 自動で動いているもの（2026年12月11日に設定、12月15日・12月23日に構成変更）

**発行（mainへのマージ）は人が行う。** 紙面の下書きまでは自動で作られるが、
Pull Request として出るだけで、マージしない限り公開されない。

| 何 | いつ | 何をする | どこで |
|---|---|---|---|
| ネタ探し | 毎晩 21:13 JST | ネタを探して `notes/news-pool.md` に追記し commit | **このMacのスケジュールタスク** |
| 発行可否レポート | 毎週木曜 8:00 JST | ネタ帳を読んで発行可否を判定し `notes/issue-readiness.md` に書いて commit | クラウドのルーティン |
| **新号の下書きPR** | 毎週木曜 10:00 JST | 発行可否レポートが「発行できる」なら、全12面＋7点セットのうち6つを書いて `draft/issue-YYYY-MM-DD` ブランチに置き、**PRを出す（マージはしない）** | クラウドのルーティン |
| OGP画像の生成 | 新号をpushしたとき | 1面を撮影して `og/` に commit | GitHub Actions |
| 新号のプッシュ通知 | 新号をpushしたとき | 通知先へPOST | GitHub Actions |

### 下書きPRについて（2026年12月23日に追加）

ルーティン `trig_0168FZne3VXQELrs2irVcCZL`（claude.ai の Routines ページで見られる）。

**止まる条件を先に置いてある。** 次のどれかに当たると、何も作らずに終わる。これは失敗ではない。

- `notes/issue-readiness.md` の結論が「まだ早い」
- 今日の日付の号がすでに `issues/` にある
- 下書きPRがすでに開いている

**main には絶対にpushしない。マージもしない。** 号の日付は下書きを作った木曜になるので、
別の日に公開するなら日付の入れ替えが要る。OGP画像はマージ後にGitHub Actionsが作る（約6分）。

理事長コラムは実名の文責がかかるので、**マージ前に必ず本人が読むこと。** PR本文にもその旨が入る。

### ネタ探しがMacで動いている理由（重要）

当初クラウドのルーティンで動かしたが、**`www.mext.go.jp` などの一次情報源がクラウド環境の
ネットワーク許可外で、名前解決エラー（`getaddrinfo ENOTFOUND`）になり到達できなかった。**
12月11〜14日に集めたネタは全部「原文未確認」になり、本紙のルールでは1面に使えなかった。

ルーティンAPIの `user_declared_urls` に許可ドメインを入れても**サーバーに無視される**（`[]` のまま返る）。
許可リストはクラウド環境側の設定で、ここからは触れない。そのため12月15日にこのMacへ移した。

このMacからの到達状況（User-Agentを付けたcurlで確認済み）。

| ホスト | 状態 |
|---|---|
| www.mext.go.jp / www.bunka.go.jp / museum.bunka.go.jp | 200 |
| www.soumu.go.jp / www.stat.go.jp / www.ndl.go.jp | 200 |
| www.oecd.org / unesdoc.unesco.org | ルートは403。OECDはCDNのPDF直リンクなら取得できる |

クラウド側のルーティン（`trig_019syDZGTFAGQXgwe6pUCLE3`）は**無効化して残してある。**
将来クラウド環境で上記ドメインが許可されたら、Macのタスクを止めてこちらを有効に戻せばよい。

**Macのタスクはアプリが開いているときだけ走る。** 閉じていた場合は次回起動時に実行される。

### 守らせていること

- ネタ探しは `notes/news-pool.md` 以外を変更しない。**号は作らない**
- 発行可否レポートは `notes/issue-readiness.md` 以外を変更しない。**号は作らない**。ウェブ検索ツールも持たせていない
- どちらも force push を禁じてある
- ネタ探しは、作業ツリーに他の未コミット変更があっても触らない
- **新号を書く前に `notes/issue-readiness.md` を読むこと。** 1面候補・ジャンルの過不足・期限が迫るネタがまとめてある

**自動発行はしない。** 理由は、12面を埋めることが目的化すると「落とし穴3」（1つの話題を複数面で
使い回す）に必ず傾くこと、裏が取れないときに撤退する判断が機械には難しいこと、
署名コラムの文責が本人にあることの3点。

## 新号のプッシュ通知

新号を push すると、GitHub Actions（`.github/workflows/notify-new-issue.yml`）が
`issues/*.html` の**追加**を検知し、`<title>` と `og:description` からペイロードを組んで
`PUSH_NOTIFY_ENDPOINT` へPOSTする。app.tohobeads.jp の Service Worker が受信して通知を出す。

- **既存号の修正では通知は飛ばない**（追加＝`--diff-filter=A` のときだけ発火する）
- Secrets（`PUSH_NOTIFY_ENDPOINT` / `PUSH_NOTIFY_TOKEN`）が未設定なら、警告を出してスキップする
- 手動実行（workflow_dispatch）では `dry_run=true` で送信せずペイロードだけ確認できる

**設計・サーバー側の実装例・VAPID鍵の作り方は [`docs/push-notification.md`](docs/push-notification.md) を参照。**
サーバー側（`/api/subscribe`・`/api/notify`）は2026年9月14日時点で未実装。

## 面構成（全12面）

| 面 | 内容 |
|---|---|
| 1面 | 総合（マストヘッド／見出し帯／一面トップ／サブニュース） |
| 2面 | オピニオン（編集長コラム／編集部論説／今週の特集） |
| 3面 | 分野別ニュース・小欄短信・新着記事一覧 |
| 4面 | 公民館・社会教育 |
| 5面 | リカレント・大学 |
| 6面 | 講座・教室 |
| 7面 | 学びの催事暦（表形式） |
| 8面 | 図書館 |
| 9面 | 博物館・文化 |
| 10面 | 特集・コラム・編集後記 |
| 11面 | 紙面索引 |
| 12面 | 奥付 |

## 記事データモデル

各号の `<script>` 内 `const articles = [...]` に記事オブジェクトを置く。`openArticleDialog()` が「続きを読む」で全文ダイアログを表示し、`?goto=記事ID` または `?goto=面ID` でディープリンクできる（archive.htmlはこれを使う）。

主なフィールド: `id, articleType, title, subtitle, lead, body[], category, tags[], author, authorRole, publishedAt, updatedAt, sourceName, sourceUrl, sourcePublishedAt, factOrOpinion, editorNote, keyPoints[], relatedArticles[]`

記事種別: `NEWS / BREAKING / EDITORIAL / CHIEF_EDITOR / FEATURE / INTERVIEW / MARKET / MATERIAL / TECHNIQUE / CULTURE / BUSINESS / WORLD / OPINION / SHORTS`

`displaySlot: 'auto-op-articles-p2'` を付けると2面に自動でコラム欄が増える。`boxSlot` を付けたSHORTSは3面の該当短信枠に入る。

## 落とし穴（過去に実際に起きた事故）

### 1. p2の3ボックスは本文が2箇所にある

2面の編集長コラム・編集部論説・今週の特集は、**同じ本文がHTMLとJSの2箇所に別々に存在する**。

- 表示用の生HTML（`<div class="op-box">` 内の `<div class="col-excerpt">`）
- `articles[]` 配列内の `col-chief-editor-001` / `editorial-001` / `feature-001`（ダイアログ用）

**片方だけ書き換えると、紙面表示と検索結果が食い違ったまま気づかない。** 新号を書いたら必ず両方を確認すること。検証コマンドは下記。

### 2. 記事の使い回し

前号をコピーして日付だけ変え、本文を書き換え忘れる事故が姉妹紙で実際に起きた。特に市場分析・論説・文化コラムのような常設コーナーで起きやすい。**レンダリング後のHTMLだけでなく、`articles[]` 配列の中身も号をまたいで機械的に突き合わせること。**

### 3. 裏の取れない数字を書かない

創刊号では、内閣府「生涯学習に関する世論調査」の年齢層別数値（60代55%、70歳以上42.5%）が二次情報でしか確認できず、調査年次を特定できなかった。そのため紙面4箇所に「調査年次は未確認」と明記した。

**確認できない数字・日付は書かない。書く場合は「未確認」と明記する。推測で埋めることは絶対にしない。**

## 発行前の検証

```bash
# JS構文チェック
python3 -c "
import re;s=open('issues/YYYY-MM-DD.html').read()
open('/tmp/c.js','w').write(re.search(r'<script>(.*)</script>',s,re.S).group(1))" && node --check /tmp/c.js

# p2の3ボックスがHTML側とarticles側で一致しているか
node -e "
const fs=require('fs');
const html=fs.readFileSync('issues/YYYY-MM-DD.html','utf8');
const arr=new Function('return '+html.match(/const articles = (\[[\s\S]*?\n  \];)/)[1].replace(/;\$/,''))();
const byId={}; arr.forEach(a=>byId[a.id]=a);
const norm=t=>t.replace(/<[^>]+>/g,'').replace(/\s+/g,'').replace(/[、。「」（）]/g,'');
[...html.matchAll(/<div class=\"col-excerpt\">([\s\S]*?)<\/div>\s*<button type=\"button\" class=\"read-more\" data-article-id=\"([^\"]+)\"/g)]
.forEach(([,inner,id])=>{
  const h=norm(inner), a=byId[id]; if(!a) return console.log('✗ 未定義',id);
  const t=norm(a.body.join(''));
  console.log((t.includes(h.slice(0,60))?'✓':'✗'), id, h.length, t.length);
});"
```

タグバランスの確認と、前号との本文重複チェックも行うこと。

### p2の二重管理を構造的に防ぐ書き方（第4号以降の推奨）

`articles[]` の `body` を手で書くと、HTML側とずれる事故が起きる。**HTML側を正とし、そこから
機械的に抽出して `articles[]` を生成する**と、不一致が原理的に起きない。

```python
# HTML側の col-excerpt から本文を抜き出して articles 用の body 配列にする
def excerpt(aid, body_html):
    m = re.search(r'<div class="col-excerpt">((?:(?!</div>\s*<button)[\s\S])*?)</div>\s*'
                  r'<button type="button" class="read-more" data-article-id="'+aid+'"', body_html)
    return [re.sub(r'<[^>]+>','',p).strip() for p in re.findall(r'<p>([\s\S]*?)</p>', m.group(1))]
```

第4号・第5号はこの方式で作り、検証で「完全一致」を確認している。

## ネタ帳・取材メモ

`notes/` に地域別の取材メモがある（2026年8月5日、記者エージェント4体による取材）。

- `kaigai-kokusai-kikan.md` — ユネスコUIL、OECD、ILO、世界銀行、EU（12項目）
- `kaigai-europe.md` — 北欧、ドイツ、英国、EPALE（14項目）
- `kaigai-asia-pacific.md` — 韓国、シンガポール、中国、台湾、豪州（12項目）
- `kaigai-america-global-south.md` — 米国、カナダ、中南米、アフリカ（14項目）

各項目に「未確認」「二次情報」のフラグが立っている。**フラグの付いた情報を紙面に使うときは、必ず一次情報にあたり直すこと。**

### 記者エージェントの再取材

海外ネタを補充したいときは、サブエージェント（general-purpose）を地域別に配置する。プロンプトには必ず以下を含めること。

- 直近の情報を優先し、一次情報（機関の公式サイト）にあたる
- 発表日が確認できないものは「不明」と明記し、推測で埋めない
- 全文翻訳はせず要約にとどめる（著作権配慮）。引用は15語以内・1回まで
- 日本の制度との接点は「記者の見立て」として事実と区別する
- 成果物は `notes/` にMarkdownで書く

取材時に403やCAPTCHAで到達できなかったサイト: oecd.org、consilium.europa.eu、EPALE、gov.br/mec、unesco.org本体、survey.gov-online.go.jp（内閣府）。これらは検索結果の抜粋や公式PDFのミラーで代替し、その旨を明記すること。

## 主なネタ源

- [文部科学省 報道発表](https://www.mext.go.jp/b_menu/houdou/2026/index.html)
- [中央教育審議会 社会教育の在り方に関する特別部会](https://www.mext.go.jp/b_menu/shingi/chukyo/chukyo2/015/index.html)
- [文化庁 博物館総合サイト](https://museum.bunka.go.jp/)
- [マナパス（文科省・リカレント教育ポータル）](https://manapass.mext.go.jp/)
- [ユネスコ生涯学習研究所](https://www.uil.unesco.org/en) / [OECD Adult learning](https://www.oecd.org/en/topics/sub-issues/adult-learning.html)
- 各自治体の公民館・生涯学習ページ

## 編集方針

- 事実報道（NEWS等）と、意見・分析を含む記事（EDITORIAL・CHIEF_EDITOR・FEATURE・MARKET・BUSINESS・CULTURE）を、バッジと記事冒頭の注記で明確に区別する
- **1つの話題を複数面で角度違いに使い回さない。** 政策・現場・統計・施設・海外でジャンルを分散させる（姉妹紙で「同じ系統の記事ばかり」という指摘を受けた経緯がある）
- 全文転載はしない。公開情報を要約し、編集部の解説・見立てを加える形にする
- 出典は各記事末尾に必ず明記する
