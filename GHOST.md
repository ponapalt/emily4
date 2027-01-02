# GHOST.md

このゴーストに固有の情報です。AI エージェントは、作業の前に `AGENTS.md` とあわせて読みます。
作者が自由に書き換えるファイルで、スキル `ukagaka-developer` の更新で上書きされることはありません。

## このゴーストについて

- 名前（`ghost/master/descript.txt` の `name`）: `Emily/Phase4.5`（`id` も同じ。`title,Slapstick Beauty`）
- キャラクター（`sakura.name` / `kero.name` / `char2.name`）: Emily / Teddy / Emilio
- 作者: `[SSPBT/GL03B]Emily Development Team`（`craftmanurl,http://ssp.shillest.net/`）
- 配布先・ネットワーク更新の URL（`homeurl`）: `https://ponadocs.shillest.net/emily4/`（GitHub Pages。ゴースト本体）、`https://ponadocs.shillest.net/emily4/emily4/`（バルーン。`balloon/descript.txt`）、`https://ponadocs.shillest.net/emily4/emily4-shell/`（`shell/emily4`。`shell/emily4/descript.txt`）。以前は `http://ssp.shillest.net/ghost/emily4/`（`emily4-balloon/`、`emily4-shell/`）。配布の仕組みは「独自のルール」の「配布」を見る
- 元にしたテンプレートやゴースト: YAYA 標準テンプレート（`umeici` 系）からの派生。AYA5 時代からの継続で、`aya_*.dic` という旧来の命名を保っている
- バルーン: `emily4`（同梱。`balloon/` 以下）
- SHIORI: `yaya.dll`（SHIORI/3.0）
- SSP 本体のサンプル／ナビゲーターゴースト。GitHub の `https://github.com/ponapalt/emily4` で git 管理している。もとは SSP のソースセットの SVN（`svn://svn.shillest.net/ghost/trunk/emily4`、移行したのは r589 の作業コピーの内容）で管理していた

## ライセンス

- 辞書: CC BY-NC 4.0（<https://creativecommons.org/licenses/by-nc/4.0/deed.ja>）。`ghost/emily4` フォルダ以下全体が対象
- シェル: `shell/master` の作者は `FA-X`（`descript.txt` の `craftman`）。辞書と同じ CC BY-NC 4.0 の下にある。追加シェル・バルーンの配布、マスターシェルの改変版の配布などの可否は `readme.txt` 末尾の「ゴースト著作権意識についての事項」の一覧に作者の可否が明記されているので、シェル画像を扱う作業の前に必ずそこを読む
- 同梱シェル: `master` のほか `algesic` / `cafe2` / `emily4` / `hammock_buddies` / `kibby_fs` / `moeless`
- **このリポジトリで管理しているシェルは `shell/master` と `shell/emily4` だけ。** ほかの同梱シェル（`algesic` / `cafe2` / `hammock_buddies` / `kibby_fs` / `moeless`）は別の作者のものを預かっているだけなので、文字コードや改行コードの統一も含めて**こちらから手を入れない**
- システム辞書 `ghost/master/system`（yaya-dic）のみ Public Domain (Unlicense) で、上記とは別ライセンス

## 辞書の構成

- 文字コード: **管理下のファイルはすべて UTF-8**。辞書・入出力は `ghost/master/yaya.txt` の `charset.*` で UTF-8。`descript.txt` / `install.txt` / シェルの `surfaces.txt` / `surfacetable.txt` は先頭の `charset,UTF-8` 行で宣言しているので、**この行を消したり書き換えたりしない**。`readme.txt` には宣言を書けないので、`ghost/master/descript.txt` の `readme.charset,UTF-8` で指定している
  - 例外: `ghost/master/CharameL.txt` と `ghost/master/mop/0unit.txt` は外部ツール向けのデータなので **Shift_JIS(CP932) のまま**。編集するときは `sjis_*` ツールを使う
- 読み込む辞書（`ghost/master/yaya.txt`）: `include, system_config.txt` → `include, lilith_config.txt` → `dic, aya_*.dic` を 30 本ほど列挙。`dicdir` は使っておらず、**新しい辞書を足したら `yaya.txt` に `dic,` 行を追記する必要がある**
- 緊急モード（`ghost/master/yaya_emerg.txt`）: `include, system_config.txt` と `dic, yaya_emerg_dic.txt` のみ。`yaya_emerg_dic.txt` には辞書エラーの原因になる記述を絶対に入れない
- システム辞書: `ghost/master/system/`（yaya-dic の現行構成。**git の submodule**。`.gitmodules` で `https://github.com/YAYA-shiori/yaya-dic.git` を指す）。`system_config.txt` が、使う辞書を 1 つずつ明示して読み込む（`dicdir, system` は使わない）
  - 読み込む辞書は `system_config.txt` に書いてある: `yaya_base_config.dic`（設定値。下記）→ `system/yaya_base/shiori3.dic` → `system/yaya_base/optional.dic`。`compatible.dic` と `lint.dic` は**読み込まない**。submodule の中は書き換えられないので、上流の `_loading_order.txt` や `_loading_order_override.txt` には頼らない。上流が `yaya_base/` に辞書を足しても自動では読み込まれないので、使うなら `system_config.txt` に足す
  - 設定値は `ghost/master/yaya_base_config.dic`。上流の `system/yaya_base/config.dic` の自前コピーで、`TALK_INTERVAL` だけを上流既定の 180 から **120** に変えてある（旧 `yaya_config.txt` からの引き継ぎ。メニューの「ふつうに話す（2分間隔）」と同じ値）。設定値を変えるときはこちらを編集する。yaya-dic を更新したら、`system/yaya_base/config.dic` に変更がないか（`git -C ghost/master/system diff <旧>..<新> -- yaya_base/config.dic`）を見て、あればこちらに反映する
- あやりりす: **あやりりす本体（`system/aya_lilith/aya_lilith.dic`）は読み込まない**。独自のランダムトーク・マウス処理と衝突するため。あやりりす EX（簡易記法）だけを `lilith_config.txt` で読み込んでいる
  - `ghost/master/aya_lilith_ex_menu.dic` は、上流で `aya_lilith_ex.dic` から `aya_lilith.dic` へ移動したメニュー系関数（`メニュー` / `半分メニュー` / `メニューアイコン設定` など 9 個）を自前で持つための辞書。**削除しないこと**。`aya_anchor.dic` などが `メニュー()` を使っている

## イベントと辞書ファイルの対応

| ファイル | 主な中身 |
|---|---|
| `aya_systemex.dic` | Emily/4 のコア。起動時初期化、共通処理 |
| `aya_aitalk.dic` | ランダムトークのコア（選択・振り分け） |
| `aya_aitalk_normal.dic` | 通常のランダムトーク（本体。ここが一番大きい） |
| `aya_aitalk_datetime.dic` | 日付・時刻限定のトーク |
| `aya_aitalk_magic.dic` | 「まほう」関連のトーク |
| `aya_bootend.dic` | 起動・終了・切り替えのトーク |
| `aya_word.dic` / `aya_word_takumi.dic` | 単語辞書（ランダム語句の供給） |
| `aya_string.dic` | 文字列リソース |
| `aya_menu.dic` | メニュー（オーナードローメニューの構築） |
| `aya_mouse_core.dic` / `aya_mouse.dic` / `aya_mouse_special.dic` | マウス入力。`_core` を先に読む |
| `aya_ghostchange_core.dic` / `aya_ghostchange.dic` | ゴーストチェンジ。`_core` を先に読む |
| `aya_ghostintroduce.dic` | 他ゴーストの紹介 |
| `aya_communicate*.dic` | コミュニケート（コア／台本／大根／その他） |
| `aya_anchor.dic` | アンカー（用語解説）。`メニュー()` を使う |
| `aya_etc.dic` | 種々のイベント |
| `aya_question.dic` | 質問コーナー |
| `aya_help.dic` | ヘルプ |
| `aya_goods.dic` / `aya_music.dic` | 持ち物帳／音楽 |
| `aya_battery.dic` / `aya_application.dic` | バッテリ残量／汎用アプリケーション連携 |
| `aya_homeurl.dic` | `On_homeurl`。ただし `yaya.txt` から読まれていないテンプレートの残り（実際に効いている `On_homeurl` は `aya_string.dic` と、緊急モードの `yaya_emerg_dic.txt`）。`homeurl` を変えるときは 3 つとも、`ghost/master/descript.txt` と合わせて直す |
| `aya_lilith_ex_config.dic` | あやりりす EX の設定（ヘッダ文字、サーフェス変換） |
| `aya_lilith_ex_menu.dic` | メニュー系関数（上流から切り出して自前保持） |

新しいイベントに反応させるときに書く場所: 単発のイベントなら `aya_etc.dic`。マウス反応は `aya_mouse.dic`、トークは `aya_aitalk_normal.dic`。**どの辞書に足す場合も、新規ファイルを作ったら `ghost/master/yaya.txt` への `dic,` 行の追記を忘れないこと。**

## キャラクターとサーフェス

| スコープ | キャラクター | 人物像（一人称、口調、性格） | 使えるサーフェス |
|---|---|---|---|
| `\0`（`\h`） | Emily（エミリ／えみりぃ） | 一人称は「ボク」。人間でいう 0x10 才くらいの女の子で SSP のナビゲーター役。明るく元気だが抜けていて、ボケ担当。火の属性を持ち炎系の魔法を使う（たいてい暴発する）。サツマイモ好き、特に焼き芋 | 0 素 / 1 照れ / 2 驚き / 3 不安 / 4 はうー / 5 笑い / 6 目閉じ / 7 怒り / 8 苦笑 / 9 照れ怒り / 20 おでかけ人形 / 21 もじもじ / 24 魔法発動 / 27 疑問 / 28 冷笑 / 31 照れ目閉じ / 40 コゲコゲ / 50・51・53・55・56 料理 / 80・81 スカートめくり / 120 えへへ / 127 考え込み |
| `\1`（`\u`） | Teddy（テディ） | 一人称は「僕」。年齢不詳。「くまじゃない」火ネズミ。落ち着いた口調でツッコミ担当。おつまみの類いが好きな渋い好み | 10 素 / 11 呆れ / 12 驚き / 14 コゲコゲ / 17 怒 / 19 何かいやなことを… / 1100 TB |
| `\p[2]` | Emilio（エミリオ） | 一人称は「僕」（姉に腹を立てたときなどは「俺」）。Emily を「ねえちゃん」と呼ぶ。Emily の弟。人間でいう 0x0A 才くらい。姉に振り回されて食傷気味で、ジト目でのツッコミが多い。見た目と性格の割にプリンが好き。`char2.seriko.defaultsurface,200` | 200 素 / 201 うー / 202 驚き / 203 不安 / 204 はうー / 205 笑い / 206 目閉じ / 207 怒 / 208 苦笑 / 209 ジト目 / 214 何やってんだか / 217 ぶーたれ顔 / 218 冷笑 / 221 もじもじ / 222 おねむ / 240 コゲコゲ |

- その他のサーフェス: 500 謎ペット / 600 誰？ / 700 黒板
- 当たり判定（`shell/master/surfaces.txt` の `collision`、全 238 定義）: `Head` `Face` `Ear1` `Ear2` `Mouth` `Bust` `Ponytail` `Tail` `Leg` `Skirt` `Ribbon` `Hand` `Wing` `Antenna` `Doll` `DollSign`、および初心者向け説明用の `newbies_article1`〜`5` / `newbies_close`
- トークで使わないサーフェス: 4000〜4696 / 5001〜5508 / 6000〜6005 は `shell/master/surfacetable.txt` の `group,__disabled` で `__parts` 指定されたアニメーション用の部品。**`\s[]` で直接指定しない**
- サーフェスの一覧と名前は `shell/master/surfacetable.txt`（UTF-8）にグループ分けして書かれている。新しい表情を使う前にここを見る

## トークの書き方

- トークは `'`（シングルクォート）で囲む。`"` は `%(...)` 埋め込みが要るときだけ
- 冒頭でスコープと初期サーフェスを決める。`\u\s[10]\0\s[5]`（Teddy を出してから Emily が話し始める）や `\h\s[0]\1\s[10]`（Emily 側から）が定型
- 話し手の交代は `\1` / `\0` / `\p[2]` の直後に `\n\n` を置く。同じ側で続けるときは `\n`
- 間は `\w5`（短い間）と `\w9`（長い間）。**文節の区切りに `\w5`、文の終わりに `\w9`、話し手の交代前に `\w9\w9`** というのが基本形
- 言いよどみ・沈黙は `…\w5…\w5` と書く（`……` とは書かない）
- トークの終端は必ず `\e`
- 強調は `\f[height,20]\f[bold,1]…\f[bold,default]\f[height,default]` のように必ず `default` で戻す
- ユーザーの呼び方: 名前を知っていれば `%(username)` 系（`aya_systemex.dic` の名前処理を通す）。基本は「ご主人様」呼ばわりはしない
- 芸風はスラップスティックな掛け合い漫才。Emily がボケて Teddy か Emilio がツッコむ、という三段構成が多い

短い例（`aya_aitalk_normal.dic` より）:

```
'\u\s[10]\0\s[5]あつはなついねえ～♪\w9\w9\1はいはい。\w9\w9\0\s[3]\n\nテディってば冷たい…\w5…\w5\w9\w9\1\n\n夏場だから、\w5ちょうどいいでしょ？\e'
```

## 独自のルール

- **`readme.txt` には、ゴーストの概要とキャラクターの口調（一人称、呼び方、話し方、台詞の例）を載せておく。** SSP の MCP の `get_readme` などを通して AI に読まれるため。この `GHOST.md` は配布物に入らないので、「キャラクターとサーフェス」「トークの書き方」で口調を変えたら `readme.txt` の「しゃべり方について」も合わせて直す
- **文字コードは UTF-8 に統一済み。** かつて Shift_JIS だった `descript.txt` / `readme.txt` / `system_config.txt` / `lilith_config.txt` / `yaya_emerg.txt` / シェルの `descript.txt` / `install.txt` / `surfaces.txt` / `surfacetable.txt` も UTF-8 化してある。バルーンの `descript.txt` / `install.txt` も、`charset,UTF-8` の宣言にしてある（中身は ASCII だけ）。`charset,UTF-8` と `readme.charset,UTF-8` の宣言行に手を入れないこと。Shift_JIS のまま残しているのは `ghost/master/CharameL.txt` と `ghost/master/mop/0unit.txt` だけ
- **改行コードは、リポジトリ（git）の中では LF。** `.gitattributes` の `* text=auto eol=lf` で正規化している（SVN 時代の作業コピーは CRLF だった）。`ghost/master/system/` は上流 yaya-dic の submodule なので触らない
- **`ghost/master/system/` は上流（yaya-dic）の submodule。** 中のファイルは編集しない（編集すると submodule が dirty になり、clone した先に反映されない）。設定は `ghost/master/yaya_base_config.dic`、読み込む辞書は `system_config.txt` で調整する。更新はスキルの `update-shiori.ps1`（submodule を最新のコミットに進める）。進めたら、ゴーストのリポジトリで `ghost/master/system` の変更もコミットしないと、新しいバージョンが記録されない。clone した直後は `git submodule update --init` が要る（`git clone --recurse-submodules` でもよい）
- **git 管理（GitHub）。** バージョン管理は `git` を使う（SVN からは移行済み）。コミットと push は作者が頼んだときだけ行い、勝手にしない。clone 直後は submodule の取得（`git submodule update --init`）が要る
- **配布は GitHub Pages。** `main` / `master` への push で `auto check` が通ると、`auto deploy`（`.github/workflows/auto_deploy.yml`）が `build-site.ps1` でサイトを作って Pages に出す。ゴースト本体の nar と `updates2.dau`、バルーン（`install.txt` の `balloon.directory` のフォルダ `emily4/`）、`shell/emily4`（`emily4-shell/`。`build-site.ps1` が知らないので、ワークフローに専用の手順を足してある）のそれぞれが、別の `updates2.dau` を持つ。バルーンのフォルダ `/balloon/` はゴースト本体の更新ファイルに入れない（`.updateignore`）。載せるのは git が追跡しているファイルだけ。ローカルでは `scripts/build-site.ps1 -ListOnly` で一覧、`scripts/build-site.ps1` で `build/site/` に作って確かめられる。**nar は 3 つ**作る: `emily4.nar`（ゴースト本体。バルーン同梱。`build-site.ps1` が作る）、`emily4-shell.nar`（`shell/emily4` 単体）、`emily4-balloon.nar`（`balloon/` 単体）。後ろの 2 つは `build-nar.ps1` がゴーストのルートしか受け付けないので、ワークフローの `git archive --format=zip`（`HEAD:shell/emily4`、`HEAD:balloon`）で、追跡しているファイルをそのまま zip にしている（それぞれの `install.txt` が zip の最上位に来る）。3 つとも Pages のサイトのルートと Releases（タグ `latest`）に置かれ、Releases のメモは英語と日本語を併記している（`auto_deploy.yml` の `release-notes.md`）
- **metainfo（`.ukagaka/`）は Web アプリ向けのゴースト情報で、SSP も SHIORI も読まない。** 規格: <https://ukatech.shillest.net/metainfo-standard/README_JA>。nar と更新ファイルにも入る。置き場所の URL は `https://ponadocs.shillest.net/emily4/.ukagaka/` で、`ghost/master/descript.txt` の `metainfo` が指す。**`.ukagaka/descript.txt` の `uuid` はこの URL の文字列から計算した値（URL を UTF-8 にして MD5、そのバイト列を base64）なので、URL を変えたら計算し直す**（公式ツール: <https://ukatech.shillest.net/metainfo-standard/uuid-genner/>）。`languages` は `Japanese` のみ。`tags` は作者が決めた（全年齢、オリジナル）。`kero1.name` は Emilio（`\p[2]`）。`preview/` の画像は `shell/master` の立ち絵（作者の許可を得ている）を `scripts/dump-surface.ps1 -Surface 0,10,200` で SSP に合成させたもの（`sakura.png` = サーフェス 0、`kero.png` = 10、`kero1.png` = 200）。立ち絵を変えたら作り直す。`icon.ico` は 16x16 だけで `icon.png` は取り出せないので、置いていない
- **配布物に影響する変更は `delete.txt` に反映する。** ネットワーク更新で配布しているため、ファイルを消したり改名したりしたら `delete.txt` に消えたファイルを書き足す
- `ghost/master/yaya_variable.cfg` は保存された変数（実行時データ）。**Hidden 属性が付くと YAYA が保存に失敗して `E0057` になる**ので、属性を付けない
