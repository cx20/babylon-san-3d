# ちびBabylonさん — 軽量化モデル一式

3Dモデル「ちびBabylonさん」(glTF/GLB) のオリジナルと、それを軽量化した各バージョンをまとめたリポジトリです。

オリジナルは約 **37MB** ありますが、ローポリ化・テクスチャ圧縮・メッシュ圧縮を組み合わせて、見た目をほぼ維持したまま最小 **0.54MB**（約1/68）まで削減しています。

<table>
  <tr>
    <td align="center"><img src="thumbnails/original.webp" width="180" alt="オリジナル"><br><sub>オリジナル<br><b>36.48 MB</b></sub></td>
    <td align="center"><img src="thumbnails/lowpoly.webp" width="180" alt="ローポリ (meshopt)"><br><sub>ローポリ (meshopt)<br><b>2.37 MB</b></sub></td>
    <td align="center"><img src="thumbnails/lowpoly_draco.webp" width="180" alt="ローポリ (Draco)"><br><sub>ローポリ (Draco)<br><b>1.69 MB</b></sub></td>
    <td align="center"><img src="thumbnails/lowpoly_ultra.webp" width="180" alt="超軽量 (ultra)"><br><sub>超軽量 (ultra)<br><b>0.54 MB</b></sub></td>
  </tr>
</table>

> サムネイルは各 GLB を Babylon.js（ビューアと同じライティング）で実際に描画したものです。

---

## ファイル一覧

| ファイル | サイズ | ポリゴン数 | 頂点数 | メッシュ圧縮 | テクスチャ | 用途の目安 |
|---|---:|---:|---:|---|---|---|
| `models/ちびBabylonさん.glb` | 36.48 MB | 499,976 | 427,087 | なし | 2048px PNG ×3 | オリジナル（原本） |
| `models/ちびBabylonさん_lowpoly.glb` | 2.37 MB | 120,286 | 202,621 | meshopt | 1024px WebP ×3 | 高品質・高速デコード |
| `models/ちびBabylonさん_lowpoly_draco.glb` | 1.69 MB | 120,286 | 205,849 | Draco | 1024px WebP ×3 | 高品質・最小サイズ |
| `models/ちびBabylonさん_lowpoly_ultra.glb` | 0.54 MB | 15,000 | 11,251 | Draco | 1024px WebP ×3 | 超軽量（Web/モバイル向け） |

> サイズは 1MiB = 1,048,576 バイト換算。

### オリジナルの構成
- メッシュ 1 / マテリアル 1（PBR metallic-roughness、doubleSided）
- テクスチャ 3 枚: baseColor（diffuse） / normal / metallic-roughness、いずれも 2048×2048 PNG
- スキン・アニメーションなし
- 生成元: Khronos glTF Blender I/O v4.3.47

---

## コード生成版（スキニングアニメーション付き）

モデリングツールを使わず **Babylon.js のコードだけ** で組み立てた「ちびBabylonさん」を、スキニングアニメーション付きの glTF (GLB) として書き出したものです。

元のコード: [Babylon.js Playground #QRWLX9#35](https://playground.babylonjs.com/#QRWLX9#35)

<table>
  <tr>
    <td align="center"><img src="thumbnails/procedural.webp" width="180" alt="フル"><br><sub>フル<br><b>10.97 MB</b></sub></td>
    <td align="center"><img src="thumbnails/procedural_lowpoly.webp" width="180" alt="ローポリ (meshopt)"><br><sub>ローポリ (meshopt)<br><b>0.58 MB</b></sub></td>
    <td align="center"><img src="thumbnails/procedural_lowpoly_draco.webp" width="180" alt="ローポリ (Draco)"><br><sub>ローポリ (Draco)<br><b>0.47 MB</b></sub></td>
    <td align="center"><img src="thumbnails/procedural_lowpoly_ultra.webp" width="180" alt="超軽量 (ultra)"><br><sub>超軽量 (ultra)<br><b>0.22 MB</b></sub></td>
  </tr>
</table>

| ファイル | サイズ | ポリゴン数 | 頂点数 | メッシュ圧縮 | テクスチャ | 用途の目安 |
|---|---:|---:|---:|---|---|---|
| `models/ちびBabylonさん_procedural.glb` | 10.97 MB | 381,912 | 206,583 | なし | PNG ×5 | フル（書き出したまま） |
| `models/ちびBabylonさん_procedural_lowpoly.glb` | 0.58 MB | 99,995 | 53,564 | meshopt | WebP ×5 | 高品質・高速デコード |
| `models/ちびBabylonさん_procedural_lowpoly_draco.glb` | 0.47 MB | 99,995 | 53,716 | Draco | WebP ×5 | 高品質・最小サイズ |
| `models/ちびBabylonさん_procedural_lowpoly_ultra.glb` | 0.22 MB | 14,944 | 10,529 | Draco | WebP ×5 | 超軽量（Web/モバイル向け） |

どの版もスケルトンと 5 つのアニメーションをそのまま持っています。軽量版は関節が曲がる姿勢も考慮して簡略化しており、最小の ultra（フルの 約1/50）でも走行・手振り・握るの各姿勢で肘や膝が崩れないことを確認しています。手順は [SKILL.md](SKILL.md) の「11. スキン付きモデルの軽量化」にまとめています。

### フル版の構成

| 項目 | 内容 |
|---|---|
| メッシュ | 24（マテリアル単位で結合済み） |
| マテリアル | 23（PBR 18 ＋ unlit 5: 目 ×2・チーク・口・ワッペン） |
| テクスチャ | PNG 5 枚（目 ×2・チーク・口・ワッペン、合計 約 0.1 MB） |
| スケルトン | 61 ジョイント（Dude 互換の 58 本 ＋ ポニーテール 3 本） |
| アニメーション | `idle` 3.0 秒 / `walk` 1.2 秒 / `run` 0.72 秒 / `wave` 2.0 秒 / `grip` 3.0 秒（いずれもループ用） |
| 使用拡張 | `KHR_materials_unlit` のみ（軽量版はこれに加えて、上の「ビューア対応について」と同じ拡張を使用） |

### 書き出し方

Playground のコードをヘッドレスブラウザ上でそのまま実行し、Babylon.js の glTF エクスポータ（`GLTF2Export.GLBAsync`）で書き出したあと、`@gltf-transform` で後処理しています。

- **ボーン → ジョイントノード**: ボーンごとに `TransformNode` を作ってリンクし、ボーン向けのアニメーションをそのノード向けに付け替え
- **向きと大きさ**: ルートノード `BabylonSan` に 180° 回転（glTF の慣例どおり +Z が正面）と 0.4 倍スケール（身長 約 1.76 m）を設定。頂点やボーンの数値自体は元のコードのまま
- **目・口・チーク・ワッペン**: コードで描いた `DynamicTexture` を PNG として埋め込み、`KHR_materials_unlit` のマテリアルに変換
- **後処理**: 未使用バッファの除去、重複データの統合、冗長なキーフレームの間引き

フル版・軽量版とも、Khronos 公式 glTF Validator で **エラー0・警告0** を確認済みです。

### GLB に含まれないもの

- まばたき・ウィンク・口の開閉（実行時にテクスチャを描き直す仕組みのため。GLB は「目を開けた微笑み」で固定）
- 透視・骨格のみ表示用の解剖モデル、台座、リグ線
- ライト・カメラ・トーンマッピング（ACES）の設定。このため色の濃さや明るさは表示する側のライティングに左右され、Playground とは少し違って見えます

---

## コード生成版・大人バージョン（スキニングアニメーション付き）

同じく Babylon.js のコードだけで組み立てた「Babylonさん」の大人バージョンを、スキニングアニメーション付きの glTF (GLB) として書き出したものです。

<table>
  <tr>
    <td align="center"><img src="thumbnails/adult_procedural.webp" width="180" alt="フル"><br><sub>フル<br><b>12.43 MB</b></sub></td>
    <td align="center"><img src="thumbnails/adult_procedural_lowpoly.webp" width="180" alt="ローポリ (meshopt)"><br><sub>ローポリ (meshopt)<br><b>0.70 MB</b></sub></td>
    <td align="center"><img src="thumbnails/adult_procedural_lowpoly_draco.webp" width="180" alt="ローポリ (Draco)"><br><sub>ローポリ (Draco)<br><b>0.60 MB</b></sub></td>
    <td align="center"><img src="thumbnails/adult_procedural_lowpoly_ultra.webp" width="180" alt="超軽量 (ultra)"><br><sub>超軽量 (ultra)<br><b>0.34 MB</b></sub></td>
  </tr>
</table>

- 元のコード: [Babylon.js Playground #QRWLX9#64](https://playground.babylonjs.com/#QRWLX9#64)

| ファイル | サイズ | ポリゴン数 | 頂点数 | メッシュ圧縮 | テクスチャ | 用途の目安 |
|---|---:|---:|---:|---|---|---|
| `models/大人Babylonさん_procedural.glb` | 12.43 MB | 429,762 | 230,957 | なし | PNG ×7 | フル（書き出したまま） |
| `models/大人Babylonさん_procedural_lowpoly.glb` | 0.70 MB | 99,995 | 53,973 | meshopt | WebP ×7 | 高品質・高速デコード |
| `models/大人Babylonさん_procedural_lowpoly_draco.glb` | 0.60 MB | 99,995 | 54,140 | Draco | WebP ×7 | 高品質・最小サイズ |
| `models/大人Babylonさん_procedural_lowpoly_ultra.glb` | 0.34 MB | 14,910 | 10,712 | Draco | WebP ×7 | 超軽量（Web/モバイル向け） |

どの版もスケルトン・8 つのアニメーション・段ボール箱をそのまま持っています。軽量化の方法はちび版と同じで、走行・手振り・箱を持ち上げる／抱える姿勢で肘・膝・指が崩れないことを確認しています（手順は [SKILL.md](SKILL.md) の「11. スキン付きモデルの軽量化」）。

ultra（フルの 約1/36）がちび版の ultra（0.22 MB）ほど小さくならないのは、アニメーションが 8 本あり、キーフレームとその定義（JSON）だけで 約 0.19 MB（ファイルの半分強）を占めるためです。ポリゴンをこれ以上減らしてもサイズはほとんど変わりません。なお ultra は顔まわりや髪・靴の細部が粗くなるので、アップで見せる用途にはローポリ版が向いています。

### フル版の構成

| 項目 | 内容 |
|---|---|
| 大きさ | メートル単位（コードの設定は身長 1.62 m） |
| メッシュ | 本体 30（マテリアル単位で結合済み）＋ 段ボール箱 |
| マテリアル | 29（うち unlit 5: 目 ×2・チーク・口・袖のワッペン） |
| テクスチャ | PNG 7 枚（目 ×2・チーク・口・ワッペン・箱の紙目・箱のロゴ、合計 約 0.1 MB） |
| スケルトン | 61 ジョイント（Dude 互換の 58 本 ＋ ポニーテール 3 本） |
| アニメーション | `idle` 4.0 秒 / `walk` 1.04 秒 / `run` 0.72 秒 / `wave` 1.6 秒 / `lift` 3.6 秒 / `put` 3.6 秒 / `carry` 4.0 秒 / `carryWalk` 1.14 秒 |
| 使用拡張 | `KHR_materials_unlit` のみ（軽量版はこれに加えて、上の「ビューア対応について」と同じ拡張を使用） |

### 書き出し方（ちび版との違い）

基本の流れはちび版と同じです（ヘッドレスブラウザで実行 → Babylon.js の glTF エクスポータ → `@gltf-transform` で後処理）。違うのは次の点です。

- **アニメーション**: 元のコードは「サンプルごとの全ボーンの姿勢」を独自形式で持ち、毎フレーム自前で補間しています。これをそのままキーフレームに変換しました
- **段ボール箱**: ルートノードの子 `carried box` として同梱。箱を使うクリップ（`lift` / `put` / `carry` / `carryWalk`）では位置と傾きを動かし、使わないクリップと既定状態では拡縮 0 にして隠しています
- **繰り返さないクリップ**: `lift`（持ち上げる）と `put`（置く）は 1 回再生用です。glTF にはループの指定が無いので、再生する側で 1 回再生にしてください（このリポジトリのビューアは `lift` のあと `carry` へつなぎます）
- **服**: 既定の赤いパーカー姿だけを書き出しています（元のコードで切り替えられる白 T シャツ姿は含みません）
- **向きと大きさ**: ルートノード `BabylonSanAdult` に 180° 回転（+Z が正面）だけを設定。もともとメートル単位なのでスケールは掛けていません

フル版・軽量版とも、Khronos 公式 glTF Validator で **エラー0・警告0** を確認済みです。

### GLB に含まれないもの

- まばたき・ウィンク・口の開閉（手を振るときに口が開く演出も含む）
- 骨格のみ・半透明表示用の人体骨格モデル（外部の参照モデルを使う頭蓋・骨盤なども含む）、リグ線
- 床・ライト・環境光・トーンマッピング（ACES）の設定。このため色の濃さや明るさは表示する側のライティングに左右され、Playground とは少し違って見えます

---

## モデル比較ビューア

Babylon.js で各モデルを読み込み、画質・サイズ・ポリゴン数・実測読み込み時間を並べて比較できる Web ビューア [`index.html`](index.html) を用意しています。読み込み済みのモデルは瞬時に切り替わるため、画質の A/B 比較ができます。コード生成版を選ぶと、アニメーションの切り替えボタンが表示されます（ちび版: 待機・歩行・走行・手振り・握る／大人バージョン: 待機・歩行・走行・手振り・持ち上げる・置く・箱を持つ・箱を運ぶ）。

- **ローカル**: リポジトリ直下で簡易サーバを起動して開きます（例: `python -m http.server` → `http://localhost:8000/`）。`file://` 直開きは CORS 制限で動きません。
- **GitHub Pages**: リポジトリの Settings → Pages で `main` ブランチを公開すると、そのまま Web 上で閲覧できます。

> Draco / meshopt デコーダは Babylon.js 公式 CDN から自動読み込みされるため、初回はネット接続が必要です。

---

## どれを使えばいい？

- **とにかく軽くしたい（Web/モバイル）** → `_ultra`（0.54MB）。15,000ポリゴンながらUV崩れなしで見た目の劣化は最小限。
- **ディテール重視で軽くもしたい** → `_lowpoly_draco`（1.69MB）。オリジナルとほぼ区別がつかない品質。
- **実行時パフォーマンス重視** → `_lowpoly`（meshopt版）。デコードが軽量・高速。

### ビューア対応について
軽量版は以下の glTF 拡張を使用しています。読み込む環境が対応しているか確認してください。

| 拡張 | 使用ファイル | 対応状況 |
|---|---|---|
| `EXT_texture_webp` | すべての軽量版 | Babylon.js / three.js / model-viewer など主要ランタイムは対応 |
| `EXT_meshopt_compression` | `_lowpoly` | Babylon.js / three.js 対応（デコーダ有効化が必要な場合あり） |
| `KHR_draco_mesh_compression` | `_draco` / `_ultra` | Babylon.js / three.js 対応（Dracoデコーダの読み込みが必要） |

いずれの軽量版も Khronos 公式 glTF Validator で **エラー0・警告0** を確認済みです。

---

## 作り方・再現方法

軽量化に使用した手法・コマンド・スクリプトはすべて [SKILL.md](SKILL.md) にまとめています。
`@gltf-transform` と `meshoptimizer` があれば同じ結果を再現できます。

---

## ライセンス / クレジット
モデル「ちびBabylonさん」の権利は原著作者に帰属します。本リポジトリは軽量化の成果物と手法の記録です。
