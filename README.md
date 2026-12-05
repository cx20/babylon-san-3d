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

## モデル比較ビューア

Babylon.js で各モデルを読み込み、画質・サイズ・ポリゴン数・実測読み込み時間を並べて比較できる Web ビューア [`index.html`](index.html) を用意しています。読み込み済みのモデルは瞬時に切り替わるため、画質の A/B 比較ができます。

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
