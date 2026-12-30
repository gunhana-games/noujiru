# 脳汁ドバドバ

1回タップで連鎖スタート。玉の連鎖をのばすほど、チャンス → 激アツ → 確変 → 超確変 → 脳汁全開 → 脳汁決壊 → 脳汁ビッグバン と段階が上がる。
段階が上がるたびに図柄が回り、そろえば当たり。連鎖が止まったら、目押しの「復活チャンス」。出た脳汁は何リットル？
ブラウザで遊べる無料ゲームです。

▶ **遊ぶ：https://gunhana.com/noujiru/**

## ファイル

- `index.html` … ゲーム本体
- `scenes.js` … 数値（玉の数・爆発の大きさ・段階・倍率・図柄の出やすさ・目押しの難しさ）と、結果の称号のことば
- `audio.js` … 効果音を埋めこんだもの（手では直さない）
- `font.js` … 使う文字だけを書体から取り出して埋めこんだもの（手では直さない）
- `assets/t3/*.webp` … 立体の文字の画像（Blender で作ったもの。83枚）
- `t3.js` … 立体の文字の一覧（手では直さない）
- `assets/bgm.mp3` … BGM
- `assets/*-OFL.txt` … 書体のライセンス文（書体といっしょに置く決まり）
- `tools/` … 音・書体・立体の文字を作り直す道具（**公開しない**）
- `確認*.jpg` … 確認用の画面（**公開しない**）
- `ogp.png` / `icon.png` … SNSのカード画像とアイコン（**まだ作っていない。公開前に作る**）

## 素材（すべて商用利用OK）

| 素材 | 作者 | ライセンス | 出どころ |
|---|---|---|---|
| 書体 Dela Gothic One（角ばった太文字） | The Dela Gothic Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/delagothicone |
| 書体 Reggae One（勢いのある筆文字） | The Reggae Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/reggaeone |
| 書体 Shippori Mincho B1（極太の明朝。立体文字の絵にだけ使用） | The Shippori Mincho Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/shipporiminchob1 |
| 書体 RocknRoll One（丸い太字。立体文字の絵にだけ使用） | The RocknRoll Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/rocknrollone |
| 書体 Potta One（筆ペン。立体文字の絵にだけ使用） | The Potta Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/pottaone |
| 中国語・韓国語の画面の書体 と、言語版の立体文字の書体：Noto Sans SC・Noto Serif SC・ZCOOL KuaiLe・ZCOOL QingKe HuangYou・Ma Shan Zheng／Black Han Sans・Jua・Nanum Myeongjo・Nanum Gothic ほか | 各プロジェクトの作者 | SIL OFL 1.1 | https://github.com/google/fonts/tree/main/ofl |
| BGM「1-UP Nightclub」（音量を -18 LUFS にそろえ、96kbps に変換） | neonarkade | CC0 | https://opengameart.org/content/1-up-nightclub |
| 効果音「85 Short music jingles」から3個（jingles_HIT09／HIT11／HIT15） | Kenney（www.kenney.nl） | CC0 | https://opengameart.org/content/85-short-music-jingles |
| 効果音「Sci-fi sounds」（explosionCrunch_000／lowFrequency_explosion_000・001／forceField_000／impactMetal_001〜003） | Kenney | CC0 | https://opengameart.org/content/sci-fi-sounds |
| 効果音「50 RPG sound effects」（metalPot3／handleCoins／handleCoins2） | Kenney | CC0 | https://opengameart.org/content/50-rpg-sound-effects |
| 効果音「54 Casino sound effects」（chips-handle-3） | Kenney | CC0 | https://opengameart.org/content/54-casino-sound-effects-cards-dice-chips |
| 効果音「Interface Sounds」（glass_001・004／pluck_002／drop_002・003／maximize_007／bong_001／error_004／scroll_002・003／click_002・003／confirmation_002・003） | Kenney | CC0 | https://opengameart.org/content/interface-sounds |
| 効果音「63 Digital sound effects」（powerUp12／lowDown／zapThreeToneUp） | Kenney | CC0 | https://opengameart.org/content/63-digital-sound-effects-lasers-phasers-space-etc |
| 効果音「Level up, power up, Coin get (13 Sounds)」（Alarm／Coin01／Downer01／Rise02／Rise05／Upper01） | wobbleboxx | CC0 | https://opengameart.org/content/level-up-power-up-coin-get-13-sounds |
| 効果音「25 CC0 bang / firework SFX」（bang_03／fw_02／cannon_02） | rubberduck | CC0 | https://opengameart.org/content/25-cc0-bang-firework-sfx |
| 効果音「100 CC0 metal and wood SFX」（metal_hit_01／metal_slam_01） | rubberduck | CC0 | https://opengameart.org/content/100-cc0-metal-and-wood-sfx |
| 効果音「100 CC0 SFX」（bell_02／gong_01／splash_01／plop_02／hit_03／hit_04／slam_01） | rubberduck | CC0 | https://opengameart.org/content/100-cc0-sfx |
| 効果音「75 CC0 breaking / falling / hit sfx」（bfh1_glass_breaking_02） | rubberduck | CC0 | https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx |
| 効果音「Glass Break」 | Till | CC0 | https://opengameart.org/content/glass-break |
| 効果音「Hyper-Ultra-Fanfare」（大当たり） | Zane Little Music | CC0 | https://opengameart.org/content/hyper-ultra-fanfare |
| 光・火花・稲妻・炎・渦の絵「Particle Pack」から18枚（`assets/fx/k_*.webp`。白い光の絵に変換。ライセンス文は `assets/fx/Kenney_License.txt`） | Kenney（www.kenney.nl） | CC0 | https://opengameart.org/content/particle-pack-80-sprites |

- ライセンスは 2026-12-13 に各ページで確認した。
- **作者名の表示が必要な素材（CC-BY など）は使っていない。** 書体だけ、ライセンス文（`assets/*-OFL.txt`）をいっしょに置く決まりがある。作りかえた書体なので、名前は `NjDela` / `NjReggae` にしてある。
- 効果音は31個。1つの効果音は、上の素材を2〜5個重ねて作っている（組み合わせは `tools/build_audio.py` の表）。その場で作っている音は、連鎖の音の下にうすく足している音程だけ。
- 立体の文字は、上の2つの書体を Blender（無料の3D制作アプリ、5.3）で厚みを付けて画像にしたもの。
- 玉・枠・爆発・コインの絵は、起動の時にコードで描いている（素材ファイルなし）。

## 作り直し方

- 画面に出る文字を足した時：`PYTHONIOENCODING=utf-8 python tools/build_font.py <DelaGothicOne-Regular.ttf> <ReggaeOne-Regular.ttf> .` → `index.html` の `font.js?v=` を1つ増やす。
- 立体の文字を足す時：`tools/build_text3d.py` の LIST に足して `PYTHONIOENCODING=utf-8 python tools/build_text3d.py <DelaGothicOne-Regular.ttf> <ReggaeOne-Regular.ttf> .`（Blender が要る。2分ほど）→ `t3.js?v=` を1つ増やす。一覧にない文字は、ふつうの文字で出る。
- 効果音を入れかえる時：`tools/build_audio.py` の表を直して `python -I tools/build_audio.py <素材のフォルダ> .`

## 気をつけていること

- 実在のパチンコ台の名前・キャラ・絵・音は使わない。お金を賭ける要素はない。
- 画面が強く光るので、最初の画面に注意書きと「光：ひかえめ」の切り替えがある（端末が「動きを減らす」設定なら、最初からひかえめ）。
- ファイルを直接開いた時は、ブラウザの決まりでBGMの音量をなめらかに変えられない（鳴りはする）。公開したページでは変えられる。

## 仕上げ（2026-12-13）

- `ogp.png`（SNSのカード画像 1200×630）と `icon.png`（アイコン 512×512）を追加。作り直しは
  `PYTHONIOENCODING=utf-8 python tools/build_ogp.py <ReggaeOne-Regular.ttf> <プレイ画面の画像> .`
- 爆発を、線だけの絵から花火の絵（先に描いておく12色）に変更。
- 直したこと：数字の画像を毎コマ作り直していた／当たりで湧いた玉が当たりの表示の間に見えなかった／
  画面を隠しても音が鳴り続けた／「光：ひかえめ」が点滅に効かなかった／2度押しで追い打ちを使ってしまった／
  背の低い画面ではみ出した／順番待ちの図柄が当たっても連鎖につながらなかった。
- 「光：ひかえめ」と音のオン・オフは、次に開いた時も覚えている。

## 文字の豪華化と、図柄の演出（2026-12-14）

- 立体の文字に、金のふち（二重）・光の粒・後ろの飾り（炎／後光／宝石の粒）を足した。飾りの分の余白は `t3.js` の4つ目の数字。
  飾りを付ける文字は `tools/build_text3d.py` の `DECO` で決める。
- 図柄の演出（確率は `scenes.js` の `slot` の「演出」）：
  - 予告：順番待ちの印の色（白→青→赤→虹）、ふちのランプの色、金の玉の群れ（出たら当たり）
  - スーパーリーチ：コマ送り／通りすぎて戻る／「押せ！」（1回）／飾りが落ちる、の4通り。当たると画面が割れる
  - はずれたと見せて当たる、当たりが7に化ける「昇格」
- 予告の色は、本当の当たりやすさとつながっている（見かけだけにしない）。
- 確認用：コンソールで `__njForce = {kind:"bai", col:2, hc:2, sup:true, fin:"push"}` と入れると、その演出が出る。

## パチンコの当たり演出を調べて足したもの（2026-12-14）

実在の台の名前・絵・音は使わず、作りの考え方だけを借りた。数値は `scenes.js` の `slot` と `rush`。

- **色の順を全体で統一**：白 < 青 < 緑 < 赤 < ゼブラ < 金 < 虹（順番待ちの印・期待度の札・帯・ランプ・「押せ！」のボタン・ふちの炎）。金と虹は当たりの時にしか出ない。
- **合図を重ねる**：スーパーリーチは、熱いほど 帯 → 図柄の大写し → 金の玉の群れ と重なってから決まる。ふちの炎は色が強いほど高い。
- **一発告知**：リーチ中に回る灯と「確定！！」。
- **全回転**：7がそろったまま回って止まる。
- **フリーズ**：当たりが決まった瞬間、色と音を一瞬止めてから爆発させる。
- **段階アップ**：確変から上は、全画面の文字と光の筋。
- **脳汁RUSH**：大当たりの後、図柄が勝手に回りつづけ、当たりやすい。「◯連チャン」と、その間に増えた量を出す。
- 確認用：`__njForce = {kind:"all", col:3, heat:6, hc:6, sup:false, zen:true}` など。

## 玉を増やして、気持ちよさ優先に（2026-12-14）

- 最初の玉 62→84、段階アップで湧く玉をほぼ倍、水の玉を半分、金・虹の玉を多めに。
- **玉の補給**：残りが20個を切ると36個がドバッと湧く。回数の上限はなし（2026-12-14 に変更。前は16個・24個・3回まで）。続けて出すぎないよう1秒はあける。リーチ中は連鎖が止まっているので、リーチが終わってから。`scenes.js` の `refill`。
- 連鎖が長くなったので、段階の基準（`tiers` の `at`）と褒め言葉の基準を伸ばした。最上位は780連鎖。
- 爆発だらけの時（同時に12／18／24個以上）は、ふちの炎と光の筋が強くなる。`frenzy`。
- 段階アップは全部、全画面の文字に。増えた量が「＋◯◯」と飛ぶ。10連鎖ごとに輪。
- 重くならないように：玉は120個まで、爆発が90個をこえたら光を3つに1つだけ描く。
- 復活チャンスで復活すると、玉が最初の数（84個＋金の玉）まで戻る。上の2つの段階は 620／1000 連鎖に。

## 文字の書体を場面ごとに分け、文字に頼らない演出へ（2026-12-14）

- 立体文字の書体を5つに：極太ゴシック（数字・ロゴ・図柄・大当り）／荒い筆（激アツ・リーチ）／極太明朝（確変・確定・称号）／丸い太字（チャンス・RUSH・説明）／筆ペン（褒め言葉）。
  描き直す時は `EXTRA_FONTS=<3つの書体を置いたフォルダ>` を付ける（無いと Reggae で代用）。
- 文字の仕上げ：上のふちの白い光、面のラメ、外にもう1本の金の線、光の粒を倍に。画面では、ラメがちらちら動く層を重ねた。
- **プチュン**：復活の時、画面が横1本の線につぶれて点になって消え、真っ暗で無音 → ガラスが割れて光と稲妻と金の玉で戻る。「復活！！」の文字は出さない。図柄の「はずれて見せて当たる」も同じ。
- 稲妻（熱いリーチ・スーパーリーチ・当たり）、当たった図柄が手前に飛びだす、段階アップで光の幕が画面を横切る。

## 完成（2026-12-14）

- 大きく出る文字10個（激アツ・リーチ・スーパーリーチ・チャンス・確変突入・超確変・脳汁全開・確定・大当り・玉 補給）は、画像生成AI（ChatGPT の画像生成。作者本人が生成）で作った絵（`素材_文字/*.png` → `tools/use_ai_text.py` → `assets/t3/ai_*.webp`）。大当り・玉 補給は背景が四角く塗られていたので、文字のまわりだけ残して外側を消した。ほかの小さな文字は Blender のまま。
  差しかえは `python tools/use_ai_text.py .`。**`tools/build_text3d.py` で文字を描き直した後は、もう一度これを動かす**（`t3.js` が作り直されるため）。
- 文字の上でちらちら光るラメの層は外した（安っぽく見えるため）。
- 公開する時に載せない物：`確認*.jpg`、`文字の指示文.md`、`素材_文字/`、`tools/`。
- 最終点検：自動12回でエラー0。連鎖 412〜736、1回 37〜84秒、いちばん重いコマ 29ミリ秒。

## 演出の追加（2026-12-14）

- 本物のパチンコの映像・絵は、台を作った会社に権利があるので使わない。かわりに、自由に使える光の素材（Kenney、CC0）と、ChatGPT で作った絵を使う。
- 光の素材（いつも出る）：爆発の出た瞬間の十字の光と衝撃の輪、爆発の本体のとげとげ、追い打ち・虹の爆発の電気、本物の稲妻の絵、ふちの炎の舌、スーパーリーチの大きな渦、全画面の文字の後ろの大きな光、RUSH 中に駆けあがる光の筋。白い光の絵に、起動のあと少しずつ12色を付けておく（遊んでいる最中に止まらないように）。
- ChatGPT の絵（`素材_演出/` に入れて `python tools/build_fx.py .` → `assets/fx/` と `fx.js`。入れた物だけ出る）：
  - 背景 `bg_super`（スーパーリーチ）・`bg_kakuhen`（確変）・`bg_zenkai`（超確変から上）・`bg_rush`（RUSH）・`bg_revive`（復活チャンス）。場面が変わると、ふわっと切りかわる。
  - カットインの帯 `band_fire`・`band_thunder`（チャンス）・`band_rainbow`（虹の段階）。全画面の文字の後ろを右から左へ走りぬける。
  - 役物 `yaku_win`（当たり）・`yaku_jack`（大当り）。上から落ちて、はねて止まる。落ちた瞬間に揺れと火花。
  - 指示文は `演出の指示文.md`。
- 公開する時に載せない物に、`演出の指示文.md`・`素材_演出/` も足す。
- 重さ：光の素材は、塗る面積が増えるとカクつきやすい。爆発が40個を超えたら、新しい光は4つに1つだけ描く。さらに、遊んでいる最中に3秒で8回以上カクついた端末では、自動で光の素材（爆発の光・炎の舌・稲妻の絵）を減らす（`lowFx`）。
- 確認：自動6回でエラー0、1コマの平均 1〜2.5ミリ秒。ただし確認用の画面が裏に隠れた状態だったので、まれに大きく止まるコマが出た（素材を外すと出ない）。スマホの実機ではまだ見ていない。

## 月額メンバーのおまけ（2026-12-21）

段は共通ファイル（`gunhana-support.js`）の `window.ghMember.level()` で見る。共通ファイルが読めない時は、無料の中身でそのまま動く。

- おやつプランから：玉の着せかえ（ビー玉・真珠・宝石・溶岩）、結果のカードに「★ サポーター」。変わるのは、ふつうの玉の見た目だけ。
- ごはんプランから：ドバドバモード、当たりの演出をえらぶ、新しい当たり演出2つ（カウントダウン・シャッター）。
- 数値は `scenes.js` の `doba` と `nw`。ドバドバモードだけ、玉の補給に回数の上限（`times`）がある。
- 保存する名前：`noujiru_skin`・`noujiru_mode`・`noujiru_fx`・`noujiru_best_doba`。ふつうの自己ベスト（`noujiru_best`）とは別。
- 合言葉がない人の遊び（当たりやすさ・玉の数・記録）は、おまけを入れる前と同じ。
- 確認用：`__njForce = {kind:"bai", col:2, heat:3, hc:3, sup:false, nw:"cd"}` でカウントダウン、`nw:"sh"` でシャッター。
- 絵はコードで描いた物と、前からある立体の数字だけ。新しい素材は使っていない。

## 英語・中国語・韓国語（2026-12-30）

- 言葉は `lang/`（元は `アプリ/tools/lang/dict/noujiru/_make.py`。直したら `tools/lang/build.py noujiru`）。日本語の時は、その言語の物を読まない。
- 立体の文字は、`python -X utf8 tools/build_text3d_lang.py <書体のフォルダ> <作業フォルダ> en|zh|ko` で `assets/t3/<言語>/` と `t3-<言語>.js` を作る（`--only=revive` で一部だけ描き直す）。1言語 1〜1.5MB。
- 英語の数字は 1.23M の形（K・M・B・T…）。
