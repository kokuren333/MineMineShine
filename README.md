<p align="center"><b>日本語</b> ｜ <a href="README.en.md">English</a></p>

<p align="center">
  <a href="https://kokuren333.github.io/MineMineShine/"><img src="docs/title.jpg" alt="マインマインシャインのタイトル画面。タップすると、ブラウザでゲームが開きます" width="100%"></a>
</p>

<h1 align="center">マインマインシャイン<br><sub>Mine Mine Shine</sub></h1>

<h2 align="center">▶ <a href="https://kokuren333.github.io/MineMineShine/">ブラウザで今すぐ遊ぶ</a></h2>

<p align="center">
  無料・インストール不要。スマホの人も、上のリンクか絵をタップ。<br>
  <a href="https://github.com/kokuren333/MineMineShine/releases/latest/download/MineMineShine_windows_x64.zip">Windows 版をダウンロード</a>
  ・
  <a href="https://github.com/kokuren333/MineMineShine/releases/latest/download/MineMineShine_linux_x64.tar.gz">Linux 版をダウンロード</a>
</p>

---

**掘って、狩って、灯して、群れで潜る。**

毎回変わる地下を、マイン（発破）で割って進む 2D アクションのローグライトです。
倒したモンスターの死体を灯すと、そのままの姿で仲間になります。
地形も背景も、1 粒ずつ動く物質でできていて、割れて、燃えて、流れます。

- **狩る** — 槌・刃・杭・筒の 4 本を持ち替えて戦う。
- **灯す** — 倒したモンスターを灯して、仲間にする（3 体まで）。ボスも仲間になり、背中に乗れる。
- **組む** — スキル 739 枚とレリック 200 個を、武器と仲間に並べて、自分だけの組み立てを作る。
- **潜る** — 6 つのエリア、ボス 16 体、モンスター 48 種。地形は、種から毎回作り直される。
- **登る** — 村から空の上へ。ぎりぎりのジャンプが続く足場を頂上まで登りきると、登るたびに、レアなスキルが 3 つ手に入る。
- **友だちと** — 1〜4 人。Windows・Linux・ブラウザ・スマホをまぜて、合言葉だけで同じ部屋に入れる。

<p align="center">
  <img src="docs/village.jpg" alt="村" width="49%">
  <img src="docs/kindle.jpg" alt="倒したモンスターを灯して仲間にする" width="49%">
</p>
<p align="center">
  <img src="docs/gatekeeper.jpg" alt="最初のボス「門番」" width="49%">
  <img src="docs/boss_valley.jpg" alt="エリア 2 のボス" width="49%">
</p>
<p align="center">
  <img src="docs/ride.jpg" alt="仲間にしたボスに乗る" width="49%">
  <img src="docs/mine_blast.jpg" alt="マインで地形を割る" width="49%">
</p>
<p align="center">
  <img src="docs/boss_kiln.jpg" alt="溶岩のエリアのボス" width="49%">
  <img src="docs/inventory.jpg" alt="インベントリ。スキルを武器と仲間に並べる" width="49%">
</p>

## 遊び方

### ブラウザ

**<https://kokuren333.github.io/MineMineShine/>** を開くだけです。

- 最初に、約 100 MB を読み込みます（2 回目からは速くなります）。
- PC の Chrome・Edge・Firefox がおすすめです。

### スマホ・タブレット（ホーム画面に追加すると、全画面で遊べます）

**iPhone・iPad**

1. **Safari** で <https://kokuren333.github.io/MineMineShine/> を開く。
2. 画面の下（iPad は上）の **共有ボタン**（四角から矢印が出ている印）を押す。
3. **「ホーム画面に追加」** を選ぶ。
4. ホーム画面にできたアイコンから開く。アドレスバーの無い全画面で始まります。

**Android**

1. **Chrome** でページを開く。
2. 右上のメニュー（︙）から **「ホーム画面に追加」**（または「アプリをインストール」）を選ぶ。
3. ホーム画面のアイコンから開く。

横に持って遊びます。全画面の左右の端にボタンが出ます。縦のままだと、横にする案内が出ます。
画面が回らない時は、画面の向きのロックを外してください。

### Windows

1. [MineMineShine_windows_x64.zip](https://github.com/kokuren333/MineMineShine/releases/latest/download/MineMineShine_windows_x64.zip) をダウンロードして、ほどく。
2. 中の `MineMineShine.exe` を開く。

署名の無いプログラムなので、初めて開く時に Windows の注意が出ます。「詳細情報」→「実行」で開きます。

### Linux

```sh
tar xzf MineMineShine_linux_x64.tar.gz
./MineMineShine_linux/MineMineShine
```

x86_64、glibc 2.35 以上（Ubuntu 22.04 以降など）。X11 と OpenGL が要ります。
音は ALSA で鳴らします。音の出口が見つからない時は、無音のまま遊べます。
Ubuntu 26.04 で作って、起動を確かめました。ほかの環境では、まだ確かめていません。

## 友だちと遊ぶ（1〜4 人）

1. **全員が同じ版を使います。** 版は、タイトル画面の右下に出ます（いまは `v34 1226-CF1E`）。Windows・Linux・ブラウザは、まぜて構いません。
2. 1 人が部屋を作ります。どの版でも同じです: タイトル → 新規ゲーム → マルチプレイ → 部屋を作る。
3. 画面に出た合言葉（4 つの言葉）を、友だちに伝えます。
4. 友だちは、マルチプレイ → 合言葉で入る、で同じ合言葉を入れます。

- 部屋を作る時と入る時に、名前（12 字まで）を付けられます。名前は、頭の上に出ます。
- 合言葉は、日本語の設定ではひらがな、英語の設定ではローマ字で出ます。どちらで打っても、同じ部屋に入れます。
- はぐれた時は、ポーズ → ワープで、相手の所へ飛べます。3 人以上の時は、だれの所へ行くかを選べます。

**つながり方について。** ゲーム用のサーバーは無く、遊ぶ人どうしが直接つながります（P2P）。
そのため、いっしょに遊ぶ相手には、あなたの回線の IP アドレスが見えます。知っている人と遊んでください。
待ち合わせには公開の WebRTC トラッカーを、回線の住所を知るために公開の STUN を使います。
回線やルーターによっては、つながらない事があります。

## 操作

| 操作 | キーボード・マウス | スマホ・タブレット |
|---|---|---|
| 歩く／上下を向く | A・D ／ W・S | 左のスティック |
| ジャンプ（長押しで高く。空中でも、スタミナがある間はもう一度） | W | ジャンプのボタン |
| 回避 | Space | 回避のボタン |
| 攻撃（長押しでため） | 左クリック | 攻撃のボタン |
| マインを置く（空中でも置けます） | Q | マインのボタン |
| 死体を灯して、仲間にする | 右クリック | 死体を長押し |
| 死体からスキルを抜く | 死体の上で S を長押し | 死体の上で、スティックを下へ倒したまま |
| 拾う・使う・乗る | E | 「使う」のボタン |
| 武器を替える | F | 左の武器のボタン |
| 仲間に合図 | R | 合図のボタン |
| インベントリ | Shift | 右上のボタン |
| ポーズ（操作の一覧は、ここで見られます） | Esc | 右上のボタン |

コントローラーでも遊べます。キーの割り当ては、ポーズ → 設定で変えられます。

## 言語

ゲームは、初めは英語で始まります。日本語にするには、タイトルかポーズの **Settings → Display → Language / 言語** で「日本語」を選びます。
選んだ言語は、次からも残ります。英語の文は、いまも直している途中です。

## この版について

開発中の、テストプレイ用の版です（`v34 1226-CF1E`）。不具合が残っています。
進み具合は、ブラウザ版はそのブラウザの中に、Windows 版と Linux 版はその PC の中に残ります。

## クレジットとライセンス

- © 2026 kokuren333。無料で遊べます。このリポジトリには、ビルド済みのゲームだけを置いています（ソースコードは含みません）。
- このゲームは、プログラム・絵・音楽・効果音の制作に、生成 AI を使っています。
- 使っているオープンソースの部品と書体の一覧、ライセンスの文は [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) にあります。
