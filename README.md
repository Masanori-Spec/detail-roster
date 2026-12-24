# DetailRoster | 設定画・小物の確認視点を選ぶ

[配布ZIPをダウンロード](./DetailRoster-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 計算と比較（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

正面でピン2個を見分けられても、前後の留め具は重なって見える。ポーズが違うと斜めの角だけで十分だった間隔が足りなくなる。どの角度の設定画を追加すれば、各ポイントの間隔を同じ視点で比較できるでしょうか。

DetailRoster は、既知の3Dランドマーク座標・固定倍率の正投影カメラ候補・点間隔の検査条件から、**既存の採用視点を残して最少の追加視点を選ぶ**制作準備ツールです。同じ角度が指定した全ポーズで条件を満たすときだけ1視点として数えます。点の投影モデルです。遮蔽、表面の向き、実際の可視性は判定しません。

## 見本

候補表（配布ZIP内: `examples/costume/review.html`） / PDF（配布ZIP内: `examples/costume/review.pdf`） · 選定視点ごとの点投影図（配布ZIP内: `examples/costume/selected-views.pdf`） · Blenderカメラ・点ガイド（配布ZIP内: `examples/costume/cameras.blend`）

合成例は8点、2ポーズ、8視点・5検査。すでに採用したFrontのほか、Right、QuarterNE、QuarterSWの3角度を追加。合計4角度・追加コスト7（任意の負担点数）です。LoopGapは指定2ポーズで両点が125px以上離れる視点がNEとSWだけ、ClipDepthはRightまたはLeftだけ。左右方向指定もSWで満たします。不可例（配布ZIP内: `examples/hold/review.html`） はClipDepthの3視点要求に対し、候補は2視点しかありません。

Blender 4.3.2 で cameras.blend を開くと各ポーズがシーン Rest / Gesture に分かれ、元の座標に色付き点ガイド、名前付き候補カメラ、採用/既存フラグがあります。初期カメラはFront。任意の候補をカメラとして切り替えて使用できます。完成キャラクター、レンダリング画像ではありません。

## 自分の点で試す

Python 3.10以上・標準ライブラリのみ。Windowsでは python3 を py -3 に置換できます。

```sh
python3 detailroster.py examples/costume.json my_review
```

出力先は未作成フォルダ。plan.json（点座標・根拠・選定）、review.html / SVG（候補表）、成功時 selected-views.svg（点投影図）。コード0は成功、2は候補内に解なし、1は入力/出力エラー。見本PDFはSVGから作成。自分の入力でBlenderガイドを作る場合は、成功したplan.jsonを使って次のように実行（公式BlenderのCLIが必要、ファイル名は未作成のもの）。
```sh
blender -b --threads 2 --python-exit-code 8 --python tests/blender_check.py -- make examples/costume.json examples/costume/plan.json new-cameras.blend
```

入力例（配布ZIP内: `examples/costume.json`） をコピーして編集。

- width/height：100〜2048px、横長または正方形（width ≥ height）。pixels_per_unit：1〜64。margin：安全枠の整数画素幅。
- poses：全ポーズが同名の点を持つ1〜6ポーズ、2〜24点。原点を撮影中心、Zを上とする整数XYZ（±100）。
- views：1〜12個の重複しない水平方向。direction はXY整数2個、ノルムが整数となる非零ベクトル（±20、例 [0,-1], [3,4]）。視点はその方向から原点を見る。locked は既存保持、cost は追加負担点数0〜10000。
- tasks：1〜10検査。pairは順序付き異なる2点、posesは対象ポーズ、min_pxは正整数1〜2048、required_viewsは必要な異なる視点数1〜3（候補数以内）。
- mode：distance は画面上の2点距離、horizontal は水平距離の絶対値、right は2番目の点が1番目の点より右へ、above は2番目が上へ min_px 以上。

カメラ高さ・遠近・倍率・中心は再調整しません。各候補で両点中心が安全枠（境界含む）に入り、指定した全ポーズで距離/方向条件を満たしたときだけ合格。既存視点は全て残し、追加数、追加費用、入力順の順に最適化します。

## 範囲

点の中心の投影と指定された比較条件の範囲に限定。実物の遮蔽、面の向き、メッシュ形状、服装、ラベル重なり、撮影可能性、遠近投影、3D再構成は未対応。実際の視認性は別途モデルを見て判断してください。Blenderは実カメラ座標計算およびネイティブ保存再読込を検証しました。GPUレンダリング・対話的操作・他版Blenderは未検証です。
