# Zenn 記事の規約(書く人・レビューする人の共通の正典)

このリポジトリの `articles/*.md` を書く・直す・レビューするときの規約です。読むものは次のとおりです。

| 誰が | どう読むか |
|---|---|
| Claude Code | `CLAUDE.md` が `@AGENTS.md` でこのファイルを読み込む。執筆の手順は `.claude/skills/zenn-article/SKILL.md` |
| Codex(GitHub の PR レビュー) | このファイルの「Review guidelines」節に従う([Codex の GitHub 連携](https://developers.openai.com/codex/integrations/github)) |
| 週次レビュー・再検証のルーティン | 最初にこのファイルを読み、指摘の根拠にはこのファイルの節名を書く |

規約の正典はこのファイルと zenn-article skill の 2 つです。このファイルに全体の規約を、skill に執筆の手順・細則・検査コマンドを書きます。ルーティンのプロンプトには規約を書き写しません(書き写すと食い違うため。2026-11 に略語の扱いがプロンプトの中で逆になっていた)。

## 大原則: 必ず根拠として公式 Web Docs リンクを記載する

**事実主張には例外なく公式ドキュメントの URL を本文中に貼る。**

- 「らしい」「という」「のはず」を断定的に書かない。代わりに「[公式 doc](URL) によると ...」「[CNCF docs](URL) は ... と明示している」と書く
- 根拠を確認できない主張は書かない、または「※未検証」と明記
- 「2024 年に GA した」「価格は $0.10/h」「API field は `remote_node_networks`」のような具体的事実は、すべて引用元 URL とセット

## 公式ドキュメントの優先順位

1. **ベンダー公式 docs**: `docs.aws.amazon.com`, `cloud.google.com`, `learn.microsoft.com`
2. **CNCF / OSS プロジェクト公式**: `kubernetes.io`, `docs.cilium.io`, `argo-cd.readthedocs.io`, `external-secrets.io`, `docs.crossplane.io`, `kro.run`
3. **OSS upstream GitHub** (`README.md`, `docs/`, `Release notes`)
4. **公式 Workshop / Learning Resource**: `eksworkshop.com`, `cilium.io/blog`, `kubernetes.io/blog`
5. **AWS re:Invent / KubeCon の AWS / CNCF 公式登壇** (動画 + slide)

第三者ブログ・Qiita・Zenn・Medium は **引用しない**。一次資料を必ず辿る。

例外: 公式が存在しない場合 (例: コミュニティの慣習) は明示してその旨を断る。

## 引用記法

### インライン (推奨)

主張の直後に `[公式名](URL)` を貼る:

```markdown
EKS Hybrid Nodes は [GovCloud / China リージョンを除き利用可能](https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-overview.html)。
```

### 段落末の脚注

長文の主張群に対して:

```markdown
EKS Cluster の `remote_network_config` には `remote_node_networks` と `remote_pod_networks` の 2 つのフィールドがある[^1]。

[^1]: https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-networking.html
```

### blockquote で原文引用

仕様や API 説明を原文ベースで載せたい場合:

```markdown
> Amazon EKS Hybrid Nodes supports all commercial AWS Regions, with the exception of AWS GovCloud (US) Regions and China Regions.
>
> — [hybrid-nodes-overview](https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-overview.html)
```

## 検証方法

記事を書く前 / 編集する前に必ず以下を実施:

1. **WebFetch で公式 doc から最新情報を取得**: 古いキャッシュ情報を rely しない
2. **バージョン番号 / コマンド例 / API field 名を最新公式 doc で再確認**
3. **数値 (価格、性能、スループット) は引用元 URL と取得日時を明記**
4. **コード例は実行可能性をチェック** (実行できない場合は `# 未検証` コメント)

WebFetch で取得した内容は、引用するときに「2026-05 時点で取得した [公式 doc](URL)」と日時を明記すること。

## 文体

**スコープ**: 以下のルールは **Zenn 記事の本文** (front-matter 下の Markdown 本文) に適用します。このファイル自体や会話の応答には適用しません。

- **ですます調** を基本とする (柔らかく読みやすい技術記事の標準)。だ・である調と混在禁止
- 一人称は基本不要、客観記述
- 「私は」「自分は」は経験談として明示する箇所のみ (例: 「私の場合は Pi 4B 3 台で構成しました」)
- 「思う」「だろう」「のような気がする」は使わない。事実か推測かを明確に書き分ける
- 推測は「公式の明示がないが、X と推測される。理由は ... 」と断る
- AI が書いた文章に出やすい 4 つの癖(逆転の構図「実は」「むしろ〜が本質」/ 部分修正による全体との不整合 / 「〜の源泉」「〜の正体」のような圧縮語 / 「今回は〜に絞る」のような判断の過程)を出さない。詳細と検査用 grep は zenn-article skill の「執筆」と「自己チェック」(2026-10-12)

**書き終えたら `python3 tools/check-taibun.py` を実行し、0 件であることを確認する。**
目視では必ず漏れる。実際に漏らした形を挙げる。

- 脚注が付いて「。」で終わらない文: `README に次の記述がある[^x]:`
- 「でした。」「ました。」を違反と数える誤検出(「した」に負の後読みが要る)
- 「する」以外のう段の動詞終止形: `このモードで行う。` `そのまま使う。`

箇条書きも本文なので同じ規約に従う。ただし次は対象外とし、スクリプトの `ALLOW` に理由付きで列挙する。

- 全体が太字の見出しラベル(`- **キャッシュを PVC に置く**。説明はですます`)
- 体言止め、および「〜の場合」のような条件の列挙
- AI に渡す指示文そのもの(地の文ではない)
- 画像キャプション(`*...*`)

## 構成

### 必須セクション

```
## はじめに      ← 何を書く記事か、想定読者、前提
## (本論)
## まとめ        ← 要点 3-5 個
## 参考          ← 公式 doc URL 一覧 (本文中リンクと別に末尾でも列挙)
```

`## 参考` の先頭には、検証に使った構成ファイル(公開リポジトリ `k8s-deploy-public` の該当ディレクトリ)へのリンクを置く。公開リポジトリに無い記事は `tools/check-structure.py` の `NO_CODE` に理由を書き、リンクを貼らない。書き終えたら `python3 tools/check-structure.py` が 0 件であることを確かめる。

### 用語と略語

- 略語は、本文で最初に出るときに正式名称を併記する(例: 「Cluster Autoscaler(CA)」)。以降は略語でよい
- 同じものを別の名前で呼ばない。略語にすると決めたら、以降は略語に揃える
- コードブロック・ログ・引用の中は対象外
- 広く知られた略語(HTTP、DNS、IP、API、URL、CPU)は併記しなくてよい

### 比喩・口語

「落とし穴」「ハマる」「踏む」「叩く」「殺す」「舵を切る」のような比喩・口語・俗語は使わず、事実を具体語で書く(「注意点」「問題」「停止させた」「実行する」)。検査用の grep は zenn-article skill の「自己チェック」にある。

### H1 は不要

`front-matter` の `title:` が H1 として render される。本文は H2 (`##`) から開始。

### シリーズ物

- 冒頭に「シリーズ第 N 回」と位置付け
- 末尾に「次回予告」
- シリーズ間のリンクは Zenn の絶対 URL `https://zenn.dev/<user>/articles/<slug>` を使う (相対パスは preview と公開時で挙動が異なるため避ける)

## コードブロック

- 言語タグを必ず付ける: ` ```bash`, ` ```yaml`, ` ```hcl`, ` ```python`, ` ```typescript`
- バージョン依存のコードはコメントで version を明示:
  ```yaml
  # cilium v1.17.0 (2026-05 時点最新)
  kubeProxyReplacement: true
  ```
- 実行確認していないコードは `# 未検証` コメント
- 公式 doc から借用したコードは引用元 URL をコメントで明示:
  ```bash
  # 出典: https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-create.html
  nodeadm init --config-source file:///etc/nodeadm/nodeConfig.yaml
  ```

## 表

- 比較は表で、3 列以上推奨
- ヘッダ揃え: `| --- |`
- 表の出典が公式の場合は表の直下に URL を明記:
  ```markdown
  | 観点 | A | B |
  |---|---|---|
  | ... | ... | ... |

  出典: [公式比較ページ](URL)
  ```

## front-matter

```yaml
---
title: ""              # 50 文字以内推奨
emoji: ""              # 1 文字、記事の内容に関連
type: "tech"           # tech (技術) or idea (考察)
topics: []             # 5 個以内、小文字英数字とハイフンのみ
published: false       # 公開準備中は false
publication_name: ""   # (任意) Publication 所属時
---
```

Zenn 公式: [Zenn の Markdown 記法一覧](https://zenn.dev/zenn/articles/markdown-guide)

## 数値・価格・バージョン

すべて以下を併記:

1. **取得日時**: "2026-05 時点"
2. **引用元の公式 URL**
3. **具体的バージョン番号** (「最新」と書かない、`v1.17.0` のように)

例:

```markdown
EKS Control Plane の利用料金は $0.10 / hour (2026-05 時点、[公式 pricing ページ](https://aws.amazon.com/eks/pricing/) より取得)。
```

## 図

### 優先順位

1. **mermaid** を最優先 (Zenn が native render する、テキストで管理可能):
   ```markdown
   \`\`\`mermaid
   flowchart TB
     A --> B
   \`\`\`
   ```
   mermaid はクリックで拡大できない(インライン SVG)ため、flowchart は TB を基本とし、LR は接続 5 本以下に限る。
   sequenceDiagram の participant は 7 つ未満。ラベルは動作や役割を書き、「観測」のような抽象語だけにしない
2. **ASCII 図**: 簡素な依存関係や stepwise flow なら可。複雑なら mermaid
3. **画像 (PNG / SVG)**: AWS アイコン入りの複雑な構成図や、mermaid で表現困難なときのみ

### 画像 (drawio / PNG) ワークフロー

複雑な AWS / k8s 構成図は drawio で書いて PNG にエクスポートする。手順は以下:

1. **drawio source は別の非公開リポジトリで管理**: 記事の zenn-articles repo には .drawio を入れない (理由: 編集が必要なソースとビルド成果物の混在を避ける、また他者の repo 構成名が出ないように)
2. **diagrams.net (https://app.diagrams.net) で開いて編集**: AWS 公式アイコンは `mxgraph.aws4.*` で揃え、Tailscale / Argo / ESO / kro 等の非 AWS ロゴは公式 GitHub org の avatar URL (`https://avatars.githubusercontent.com/u/<org-id>?s=200`) を `shape=image;image=<url>` で参照
3. **PNG export**: `File > Export as > PNG` (Border 10px, Zoom 200% 推奨で高解像度)
4. **配置**: `zenn-articles/articles/images/<slug>-<n>.png` に置く
5. **参照**: 本文に `![説明文](/images/<slug>-<n>.png)` (slash 始まり、`articles/` は省略)

mermaid と PNG の併用が効果的なパターン:
- 大局アーキテクチャ図 → PNG (アイコン入り、視認性高い)
- データフロー / シーケンス → mermaid (テキストで diff 可)

### 出典明示

- 図の出典が他にある場合は URL 明記
- 自分で書いた図でも、引用元アイコンセットの URL は脚注に記載 (例: 公式 GitHub avatar、CNCF artwork、mxgraph AWS icons)

## Zenn 独自記法

[公式記法ガイド](https://zenn.dev/zenn/articles/markdown-guide) を必ず参照。

主要記法:

- メッセージブロック: `:::message`, `:::message alert`
- 折りたたみ: `:::details`
- TeX: `$...$` (インライン), `$$...$$` (ブロック)
- リンクカード: 直接 URL 1 行を書くと自動で linkCard 化
- コードブロックのファイル名: `` ```yaml:path/to/file.yaml ``
- 脚注: `[^1]` と `[^1]: 内容`

## AI 利用の明示

外部公開する Zenn 記事には、本文中に **AI を利用していることを示す注意書き** を入れる。透明性の確保が目的。

- 配置: 「はじめに」セクションの末尾、または記事冒頭の `:::message` ブロック
- 文言例:
  ```markdown
  :::message
  本記事の文章生成・編集には AI (Anthropic Claude) を活用しています。技術的事実は筆者が公式ドキュメントを引用して検証していますが、誤りや改善点があればコメント等でご指摘ください。
  :::
  ```
- 「Claude Code 由来フッター」 (`🤖 Generated with [Claude Code](...)` 等) は **記載しない** (内部リポの PR/commit に入れない方針と整合)。あくまで「本文の中での読者向け notice」として扱う

## 禁止事項

- **個人情報を絶対に書かない**: PAT (`ghp_*`, `github_pat_*`), AWS access key, 自宅 IP, GitHub App private key, OAuth token, Tailscale tskey。実 LAN IP(192.168.x)、実 Tailscale IP、AWS アカウント ID、実 ARN も書かない。置き換えるときのダミーは `192.0.2.x` / `100.64.0.10` / `example.ts.net` / `111111111111`
- **未公開の AWS / GCP / Azure サービス名 / バージョンを書かない**
- **推測を断定的に書かない**
- **他者の記事の文章コピー禁止**: 引用は引用記法 (`>` blockquote) + URL 明示で
- **「弊社では」「うちでは」 は使わない** (Zenn は個人ベース)
- **マーケティング表現 / 製品売り込み** は避ける、技術記事に徹する

## 公開前チェックリスト

`published: true` に変える前に以下を全部チェック:

- [ ] front-matter (title, emoji, type, topics, published) が正しい
- [ ] 全リンクが live (404 や redirect になっていない)
- [ ] **全事実主張に公式 doc URL が付いている** (★ 最重要)
- [ ] バージョン番号 / 価格 / API 名がすべて最新公式と一致
- [ ] 「はじめに」と「まとめ」「参考」セクションがある
- [ ] 文字数 1,500〜5,000 (深掘り編は超えて OK)
- [ ] `npx zenn preview` で目視確認
- [ ] 個人情報 (PAT, secret, 自宅 IP, 実 IAM ARN 等) なし
- [ ] スペルチェック (技術用語のスペルミスがないか)
- [ ] コードブロックの言語タグ付与済み
- [ ] 表のヘッダ揃えできている
- [ ] シリーズ物なら次回予告 / 前回リンクあり
- [ ] `published: false` → `true`

## Claude 自身への運用ルール

### 記事を書き始める前

1. ユーザーが「<トピック> の Zenn 記事を書いて」と依頼してきたら、まず **WebFetch で公式 doc から最新情報を取得**してから書き始める (キャッシュ知識 rely しない)
2. 関連する複数の公式 doc URL を確認し、引用候補として控えておく
3. バージョン番号、API field 名、価格は **WebFetch で再確認**

### 記事を書き終えたあと、必ず自己チェック

書き終えたら、内部で以下のチェックを実施し、ユーザーに報告する:

```
チェック結果:
- 事実主張の数: N 個
- 公式 URL 引用数: M 個
- リンクなし主張: K 個 (★ K=0 を目指す)
- WebFetch で確認済みバージョン: 一覧
```

`K > 0` の場合、その主張に対する公式 URL を探し直し、見つからなければ主張を削るか「※未検証」を付ける。

### ユーザーへの推奨

新規記事の依頼時には、ユーザーに以下を確認:

- ターゲット読者層 (初心者 / 中級 / 上級)
- 文字数の目安 (短編 1,500 / 標準 3,000 / 深掘り 5,000+)
- シリーズに組み込むかスタンドアロンか
- 既存記事との重複回避

### 既存記事の編集時

- 公式 doc URL のない主張を発見したら、明示的にユーザーに「ここは公式 URL がないので追加するか主張を削るか」と確認
- バージョン番号が古い場合は WebFetch で最新版を確認し、両方の表記を提示

## Review guidelines

記事をレビューするとき(Codex の PR レビュー、週次レビュー、その再検証)の基準です。

### 指摘してよいこと

レビューの前に、このファイルと `.claude/skills/zenn-article/SKILL.md` を読む。指摘はこの 2 つに書いてある規約に違反するものだけにし、根拠としてファイル名と節名を書く(例: AGENTS.md「用語と略語」)。どちらにもない好みを違反として挙げない。規約が足りないと思ったら、違反ではなく「規約の追加の提案」として分けて書く。

| 優先度 | 対象 |
|---|---|
| P1(誤り・安全) | 一次資料の URL が無い事実主張、原文と一致しない引用、第三者ブログの引用、個人情報、記事内の数値・件数・節番号の矛盾 |
| P2(わかりにくさ) | 予告・表・本文・図・まとめで対象範囲が食い違う、前提知識なしで読めない段落、略語の初出に正式名称が無い、図が横長・ラベルが抽象語だけ |
| P3(表記) | 同じものの呼び名の揺れ、比喩・口語、クリックしないと読めない画像 |

### 確かめ方

- **引用(blockquote と「」)は引用元を実際に取得して一字一句照合する。** 取得できない(egress の制限など)ときは、検索結果の抜粋で「不一致」と断定しない。上流の docs リポジトリ(GitHub)で照合するか、「直接照合できず未確認」と書く
- 引用元が書き換わっていることがある。照合した URL と日付を指摘に書く
- 指摘には該当の文を短く引用し、行番号、違反の内容、直し方を 1〜2 文で書く
- 実測値は「筆者環境で実測(YYYY-MM)」と書かれていれば出典は要らない。公知の仕様と混ぜて書かれていたら指摘する

### 指摘しないこと

- リンク切れとバージョンの鮮度(別の仕組みで確かめる)
- コードブロック・ログ・引用の中の表記

## 推奨参照リソース (Claude 自身用ブックマーク)

### AWS EKS / Hybrid Nodes
- https://docs.aws.amazon.com/eks/latest/userguide/
- https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-overview.html
- https://aws.amazon.com/eks/pricing/
- https://www.eksworkshop.com/

### Kubernetes 全般
- https://kubernetes.io/docs/
- https://kubernetes.io/blog/
- https://kubernetes-sigs.github.io/

### Cilium / eBPF
- https://docs.cilium.io/
- https://ebpf.io/
- https://github.com/cilium/cilium

### Kro
- https://kro.run/
- https://kro.run/docs/getting-started/Installation
- https://github.com/kro-run/kro

### External Secrets / Crossplane / ACK
- https://external-secrets.io/
- https://external-secrets.io/latest/introduction/overview/
- https://docs.crossplane.io/
- https://aws-controllers-k8s.github.io/community/

### Argo (Workflows / Events / CD)
- https://argo-workflows.readthedocs.io/en/latest/
- https://argoproj.github.io/argo-events/concepts/sensor/
- https://argoproj.github.io/argo-events/eventbus/eventbus/
- https://argoproj.github.io/argo-events/eventbus/jetstream/
- https://argoproj.github.io/argo-events/sensors/filters/data/
- https://argo-cd.readthedocs.io/

### NATS / JetStream
- https://docs.nats.io/nats-concepts/jetstream
- https://docs.nats.io/nats-concepts/jetstream/streams
- https://docs.nats.io/nats-concepts/jetstream/consumers
- https://docs.nats.io/running-a-nats-service/nats_admin/monitoring
- https://github.com/nats-io/prometheus-nats-exporter

### Tailscale
- https://tailscale.com/kb/1085/auth-keys
- https://tailscale.com/kb/1215/oauth-clients
- https://tailscale.com/kb/1213/webhooks
- https://tailscale.com/kb/1028/key-expiry

### AWS Auto Scaling / Secrets Manager
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/start-instance-refresh.html
- https://docs.aws.amazon.com/secretsmanager/latest/userguide/

### Zenn
- https://zenn.dev/zenn/articles/zenn-cli-guide
- https://zenn.dev/zenn/articles/markdown-guide
- https://zenn.dev/zenn/articles/connect-to-github

## このガイドラインの更新

このガイドラインも生きたドキュメント。以下のタイミングで更新:

- 新しい公式リソースが登場 → 推奨参照リソース節に追加
- Zenn の仕様変更 → 該当節を改訂、変更日時と差分を記録
- 既存記事を書き直して気づいた追加ルール → 該当節に追記
- ユーザーが新しい執筆ルール / 指針を提示 → 即時反映

最終更新: 2026-11-29 (CLAUDE.md から AGENTS.md に移して追跡対象にした。Review guidelines、用語と略語、参考の先頭の構成ファイル、mermaid の向き、ダミーの値を追加)
