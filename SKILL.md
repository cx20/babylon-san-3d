# SKILL: glTF/GLB モデルのローポリ化＋テクスチャ圧縮による軽量化

大きな glTF/GLB モデル（本件では約37MB）を、**見た目をほぼ維持したまま大幅に軽量化**するための手法・手順・落とし穴をまとめたもの。
本件では最終的に **37MB → 0.54MB（約1/68）** を、UV崩れなし・バリデーションエラー0で達成した。

- 対象: 静的モデル（スキン・アニメーションなし）、1メッシュ / 1マテリアル / PBRテクスチャ3枚
- スキン・アニメーション付きモデル（コード生成版）の場合は「[11. スキン付きモデルの軽量化](#11-スキン付きモデルの軽量化コード生成版)」
- 最重要ノウハウは「[6. 極限ローポリ化とUV割れ問題](#6-極限ローポリ化とuv割れ問題最重要)」

---

## 0. 前提ツール

```bash
# 作業用フォルダを作って必要パッケージを導入
mkdir tools && cd tools && npm init -y
npm install @gltf-transform/cli @gltf-transform/core @gltf-transform/extensions \
            @gltf-transform/functions meshoptimizer mikktspace gltf-validator
```

- `@gltf-transform/cli` … 定型処理（簡略化・リサイズ・WebP化・meshopt/Draco圧縮）の CLI
- `@gltf-transform/core` + `functions` + `meshoptimizer` … 独自スクリプト（属性考慮の簡略化など）用
- `mikktspace` … タンジェント再生成
- `gltf-validator` … Khronos 公式バリデータ

> Windows のシェル作業ディレクトリが `tools/` 内にあると `node_modules` を消せなくなる（ロック）。削除時は必ず親ディレクトリへ `cd` してから `rm -rf tools`。

---

## 1. まず中身を診断する（どこが重いか）

軽量化の前に「サイズの主因」を必ず特定する。ジオメトリが重いのか、テクスチャが重いのかで打ち手が変わる。

```bash
npx gltf-transform inspect model.glb
```

本件の内訳:

| 要素 | 内訳 | サイズ |
|---|---|---:|
| ジオメトリ | 499,976 三角形 / 427,087 頂点 | 約 26.5 MB |
| テクスチャ | 2048² PNG ×3（diffuse/normal/metallic-roughness） | 約 11.7 MB |

→ **主因はジオメトリ**。ローポリ化が最大の効きどころ、テクスチャ圧縮が次点、と判断できる。

診断で見るべき点:
- 三角形数・頂点数（頂点 ≫ 三角形なら**属性シームで頂点が大量分割**されている → 後述の下限問題に直結）
- テクスチャの枚数・解像度・フォーマット
- スキン/アニメーション/複数マテリアルの有無

---

## 2. テクスチャ圧縮（効果が大きく副作用が少ない）

```bash
# 解像度を落とす（2048 → 1024 で約1/4）
npx gltf-transform resize in.glb out.glb --width 1024 --height 1024
# PNG → WebP（可逆に近い品質で大幅減）
npx gltf-transform webp in.glb out.glb --quality 85
```

本件では 2048² PNG ×3（11.7MB）→ 1024² WebP ×3（約0.35MB）。
**注意**: テクスチャ解像度は「イナズマ線」等の UV 由来アーティファクトには効かない（あれは幾何/UVの問題）。ノイズが出たら解像度ではなくジオメトリ側を疑う。

---

## 3. メッシュ圧縮（meshopt / Draco）

ジオメトリのバイト列を圧縮する。ポリゴン数は変わらない。

```bash
# meshopt（デコード軽量・高速、実行時パフォーマンス向き）
npx gltf-transform meshopt in.glb out.glb
# Draco（圧縮率が高くファイル最小、デコードにDracoデコーダが必要）
npx gltf-transform draco in.glb out.glb
```

本件比較（同じ120kポリゴン）: meshopt = 2.37MB / Draco = 1.69MB。**サイズ最優先なら Draco、実行時速度重視なら meshopt**。

---

## 4. 標準的な簡略化（デシメーション）

```bash
npx gltf-transform simplify in.glb out.glb --ratio 0.15 --error 0.001
```

`--ratio` は残す頂点の割合、`--error` は許容誤差（メッシュ半径に対する比）。
内部で meshoptimizer の簡略化を使用。**属性の連続性（UV・法線シーム）を尊重するため品質は高いが、下限がある**（次項）。

本件では ratio を下げても **約110,000〜120,000ポリゴンで頭打ち**になった。

---

## 5. 簡略化の「下限」の正体 — 属性シーム

meshoptimizer の通常の簡略化は、**属性が不連続な境界（＝シーム）を跨ぐ頂点の結合を原則行わない**。
そのためシームが多いメッシュは、いくら ratio を下げても一定ポリゴン数で止まる。

シームには2種類ある:
- **UVシーム**: テクスチャの島の境界。跨いで結合すると1三角形がテクスチャの別領域を跨ぎ **UVが破綻（イナズマ線）** する。
- **法線シーム（ハードエッジ）**: 折り目・面の切り替え。跨いで結合しても **UVは壊れない**（見た目は陰影が滑らかになるだけ）。

本件で頂点が 427,087（三角形499,976に対し過多）だったのは、髪やハードエッジによる**法線シームでの頂点分割が大量にあった**ため。
→ **下限を作っていた主因は UV シームではなく法線シームだった。** これが後述の突破口になる。

診断方法（頂点の分割理由を切り分ける）:
- 位置＋UV が一致し法線だけ違う頂点数 → 法線シーム由来（結合してもUV安全）
- 位置は同じだが UV が違う頂点数 → UVシーム由来（結合するとUV破綻）

---

## 6. 極限ローポリ化とUV割れ問題（最重要）

下限（約11万）より大幅に下げたい場合の手法と、その罠。

### ❌ やってはいけない: `simplifySloppy`
トポロジもシームも無視して間引くため 12,000ポリゴン等まで一気に落ちるが、**UVを跨いで結合するのでテクスチャが全面的に破綻**（稲妻状ノイズ）。低ポリだが使い物にならない。

### △ 惜しい: 位置のみで頂点結合 → 簡略化
位置一致の頂点をすべて結合すると法線シームは消えて低ポリ化できるが、**UVシームも跨いで結合してしまう**（本件では約22,600箇所）。結果、シーム線に沿って細い割れ目（弱いイナズマ線）が残る。

### ✅ 正解: 「位置＋UV が一致する頂点だけ」を結合 → 簡略化
- **位置も UV も同じで法線だけ違う頂点を統合** → 簡略化を妨げていた**法線シームだけを除去**
- **UVシームは1つも壊さない** → 簡略化時に自動的にロックされ、1三角形がテクスチャの別領域を跨ぐことが**構造上起きない（＝UV割れゼロ）**
- 本件では 427,087 → 266,095 頂点に統合でき、そこから **15,000ポリゴン（誤差0.0013）** まで割れなしで到達

### 仕上げ（品質確保に必須）
1. **法線を再計算**（面積加重スムーズ法線）。頂点を統合・削除したので元の法線は不整合になる。
2. **タンジェントを再生成**（MikkTSpace）。法線マップを正しく表示するため。省略するとバリデータ警告 `MESH_PRIMITIVE_GENERATED_TANGENT_SPACE` が出る。タンジェント生成前に `unweld()` が必要。

---

## 7. 検証

```js
// tools/val.mjs
import fs from 'fs';
import validator from 'gltf-validator';
const r = await validator.validateBytes(new Uint8Array(fs.readFileSync(process.argv[2])));
console.log('errors:', r.issues.numErrors, 'warnings:', r.issues.numWarnings,
            '| ext:', (r.info?.extensionsUsed || []).join(','));
```
```bash
node tools/val.mjs out.glb   # errors: 0 warnings: 0 を目標
```

---

## 8. 各バージョンの再現手順

### `_lowpoly`（120kポリゴン / meshopt / 2.37MB）
```bash
npx gltf-transform simplify original.glb s1.glb --ratio 0.15 --error 0.001
npx gltf-transform resize   s1.glb s2.glb --width 1024 --height 1024
npx gltf-transform webp     s2.glb s3.glb --quality 80
npx gltf-transform meshopt  s3.glb lowpoly.glb
```

### `_lowpoly_draco`（120kポリゴン / Draco / 1.69MB）
最後の圧縮を `draco` に差し替えるだけ:
```bash
npx gltf-transform simplify original.glb s1.glb --ratio 0.15 --error 0.001
npx gltf-transform resize   s1.glb s2.glb --width 1024 --height 1024
npx gltf-transform webp     s2.glb s3.glb --quality 80
npx gltf-transform draco    s3.glb lowpoly_draco.glb
```

### `_ultra`（15kポリゴン / Draco / 0.54MB / UV割れなし）
下記スクリプト（本手法の核心）で幾何処理 → CLIでテクスチャ・圧縮。
```bash
node tools/cleanSimplify.mjs original.glb 15000 cl1.glb
npx gltf-transform resize cl1.glb cl2.glb --width 1024 --height 1024
npx gltf-transform webp   cl2.glb cl3.glb --quality 85
npx gltf-transform draco  cl3.glb ultra.glb
```

#### `tools/cleanSimplify.mjs`
```js
import { NodeIO } from '@gltf-transform/core';
import { ALL_EXTENSIONS } from '@gltf-transform/extensions';
import { prune, dedup, unweld, tangents } from '@gltf-transform/functions';
import { MeshoptSimplifier } from 'meshoptimizer';
import { generateTangents } from 'mikktspace';

const INPUT = process.argv[2], TARGET = parseInt(process.argv[3] || '15000', 10), OUT = process.argv[4];
await MeshoptSimplifier.ready;
const io = new NodeIO().registerExtensions(ALL_EXTENSIONS);
const doc = await io.read(INPUT);

for (const mesh of doc.getRoot().listMeshes()) for (const prim of mesh.listPrimitives()) {
  const posAcc = prim.getAttribute('POSITION'), uvAcc = prim.getAttribute('TEXCOORD_0');
  const idxAcc = prim.getIndices();
  const pos = posAcc.getArray(), uv = uvAcc.getArray();
  const idx = new Uint32Array(idxAcc.getArray());
  const vc = pos.length / 3;

  // bbox からトレランスを決める
  let mn = [Infinity, Infinity, Infinity], mx = [-Infinity, -Infinity, -Infinity];
  for (let i = 0; i < vc; i++) for (let c = 0; c < 3; c++) { const v = pos[i * 3 + c]; if (v < mn[c]) mn[c] = v; if (v > mx[c]) mx[c] = v; }
  const ext = Math.max(mx[0] - mn[0], mx[1] - mn[1], mx[2] - mn[2]);
  const tol = ext * 1e-4, uvtol = 1e-4;

  // ★核心: 位置＋UV が一致する頂点だけ結合（法線シームだけ除去 / UVシームは保持）
  const g = new Map(), order = [], remap = new Uint32Array(vc);
  for (let i = 0; i < vc; i++) {
    const k = Math.round(pos[i*3]/tol) + '_' + Math.round(pos[i*3+1]/tol) + '_' + Math.round(pos[i*3+2]/tol)
            + '|' + Math.round(uv[i*2]/uvtol) + '_' + Math.round(uv[i*2+1]/uvtol);
    let n = g.get(k); if (n === undefined) { n = order.length; g.set(k, n); order.push(i); } remap[i] = n;
  }
  const wc = order.length;
  const wpos = new Float32Array(wc * 3), wuv = new Float32Array(wc * 2);
  for (let n = 0; n < wc; n++) { const o = order[n]; wpos[n*3]=pos[o*3]; wpos[n*3+1]=pos[o*3+1]; wpos[n*3+2]=pos[o*3+2]; wuv[n*2]=uv[o*2]; wuv[n*2+1]=uv[o*2+1]; }
  const wi = new Uint32Array(idx.length); for (let i = 0; i < idx.length; i++) wi[i] = remap[idx[i]];

  // UV を属性に入れて簡略化（UVシームは自動ロック → 割れゼロ）
  const AST = 2; const attrs = new Float32Array(wc * AST);
  for (let i = 0; i < wc; i++) { attrs[i*AST] = wuv[i*2]; attrs[i*AST+1] = wuv[i*2+1]; }
  let t = TARGET * 3; if (t > wi.length) t = wi.length; t -= t % 3;
  const [dst, err] = MeshoptSimplifier.simplifyWithAttributes(wi, wpos, 3, attrs, AST, [1.0, 1.0], null, t, 1.0, ['Sparse']);

  // 未使用頂点を詰める
  const m2 = new Map(), o2 = []; for (const oi of dst) if (!m2.has(oi)) { m2.set(oi, o2.length); o2.push(oi); }
  const fi = new Uint32Array(dst.length); for (let i = 0; i < dst.length; i++) fi[i] = m2.get(dst[i]);
  const fc = o2.length;
  const fpos = new Float32Array(fc * 3), fuv = new Float32Array(fc * 2);
  for (let n = 0; n < fc; n++) { const o = o2[n]; fpos[n*3]=wpos[o*3]; fpos[n*3+1]=wpos[o*3+1]; fpos[n*3+2]=wpos[o*3+2]; fuv[n*2]=wuv[o*2]; fuv[n*2+1]=wuv[o*2+1]; }

  // 法線を再計算（面積加重スムーズ）
  const fn = new Float32Array(fc * 3);
  for (let f = 0; f < fi.length; f += 3) {
    const a = fi[f], b = fi[f+1], c = fi[f+2];
    const ax = fpos[a*3], ay = fpos[a*3+1], az = fpos[a*3+2];
    const ex1 = fpos[b*3]-ax, ey1 = fpos[b*3+1]-ay, ez1 = fpos[b*3+2]-az;
    const ex2 = fpos[c*3]-ax, ey2 = fpos[c*3+1]-ay, ez2 = fpos[c*3+2]-az;
    const nx = ey1*ez2 - ez1*ey2, ny = ez1*ex2 - ex1*ez2, nz = ex1*ey2 - ey1*ex2;
    for (const v of [a, b, c]) { fn[v*3]+=nx; fn[v*3+1]+=ny; fn[v*3+2]+=nz; }
  }
  for (let i = 0; i < fc; i++) { const x=fn[i*3], y=fn[i*3+1], z=fn[i*3+2]; const l=Math.hypot(x,y,z)||1; fn[i*3]=x/l; fn[i*3+1]=y/l; fn[i*3+2]=z/l; }

  prim.setAttribute('POSITION',   doc.createAccessor().setType('VEC3').setBuffer(posAcc.getBuffer()).setArray(fpos));
  prim.setAttribute('TEXCOORD_0', doc.createAccessor().setType('VEC2').setBuffer(uvAcc.getBuffer()).setArray(fuv));
  prim.setAttribute('NORMAL',     doc.createAccessor().setType('VEC3').setBuffer(posAcc.getBuffer()).setArray(fn));
  if (prim.getAttribute('TANGENT')) prim.setAttribute('TANGENT', null);
  prim.setIndices(doc.createAccessor().setType('SCALAR').setBuffer(idxAcc.getBuffer()).setArray(fi));
  console.log(`weld ${vc}->${wc} (pos+uv); simplify -> tris ${fi.length/3}, verts ${fc}, err ${err.toFixed(4)}`);
}

// タンジェント再生成（unweld が前提）→ 不要データを掃除
await doc.transform(unweld(), tangents({ generateTangents }), prune(), dedup());
await io.write(OUT, doc);
console.log('wrote', OUT);
```

---

## 9. 結果まとめ

| 版 | ポリゴン | サイズ | 手法の要点 |
|---|---:|---:|---|
| オリジナル | 499,976 | 36.48 MB | — |
| lowpoly | 120,286 | 2.37 MB | 標準simplify + WebP + meshopt |
| lowpoly_draco | 120,286 | 1.69 MB | 標準simplify + WebP + Draco |
| **ultra** | **15,000** | **0.54 MB** | **pos+UV結合 → 属性考慮簡略化 → 法線/タンジェント再生成 → WebP + Draco** |

---

## 10. 教訓・チェックリスト

- [ ] 軽量化前に必ず `inspect` で主因（幾何 or テクスチャ）を特定する
- [ ] 頂点数 ≫ 三角形数 なら属性シームで分割過多。**下限の主因は法線シームであることが多い**
- [ ] 標準simplifyの下限を超えたいときは **「位置＋UV一致の頂点だけ結合」してから簡略化**（UV割れを構造的に防ぐ）
- [ ] `simplifySloppy` はUVを破壊するので、テクスチャ付きモデルには使わない
- [ ] 頂点を触ったら **法線再計算** と **タンジェント再生成（unweld必須）** をセットで行う
- [ ] テクスチャ由来でないノイズ（イナズマ線）に解像度を上げても無駄。幾何/UVを疑う
- [ ] 圧縮は用途で選ぶ: サイズ最小=**Draco** / デコード高速=**meshopt**
- [ ] 最後に **glTF Validator でエラー0・警告0** を確認
- [ ] さらに完璧にしたい場合は、ローポリ用にUVを展開し直して**テクスチャをベイクし直す**（Blender等）— 本手法は既存UVを流用する範囲での最善

---

## 11. スキン付きモデルの軽量化（コード生成版）

`ちびBabylonさん_procedural.glb`（スキン 1 / 61 ジョイント / アニメーション 5 / 24 メッシュ / 381,912 ポリゴン / 10.97MB）を、アニメーションを保ったまま **0.22MB（約1/50）** まで軽量化した手順。

### 静的モデルとの違い

- **サイズの主因は頂点データ**。テクスチャは目・口などの小さな PNG 5 枚（約 0.1MB）だけなので、テクスチャ圧縮の効果は小さい。
- **簡略化はバインド姿勢の形しか見ない**。真っ直ぐな袖や脚は「輪切りの頂点が無くても形が変わらない」と判断されるので、関節まわりの頂点が消えて曲げたときに潰れるおそれがある。
- 部品が非常に多い（髪の房・指・縫い目など）。メッシュごとに同じ比率で削ると、細かい部品に無駄にポリゴンが残る。
- スキンの重み（`JOINTS_0` / `WEIGHTS_0`）は、残った頂点のものをそのまま使えばよい（簡略化は既存の頂点を選ぶだけで、新しい頂点は作らない）。

### 方針: アニメーションの姿勢を簡略化に見せる

いくつかの姿勢（走行 4 コマ・手振り・握る）で各頂点をスキニングした位置を計算し、**頂点属性として** `simplifyWithAttributes` に渡す。

- 剛体的に動くだけの部分は、どの姿勢でも位置が線形に決まるので誤差が増えず、従来どおり削れる
- **曲がる関節まわりだけ**が「削ると姿勢時の形が崩れる」と評価され、自動的に頂点が残る

あわせて行うこと:

1. **結合**: 位置・UV・スキンの重みが一致し、法線の向きが近い（25° 以内）頂点だけを結合。筒の継ぎ目で簡略化が止まるのを防ぎつつ、キャップの縁などのハードエッジは残す。残った頂点の法線は元の値（結合分は平均）をそのまま使えるので、再計算は不要
2. **全メッシュをまとめて 1 回で簡略化**: メッシュごとに比率を決めるのではなく、全体の目標ポリゴン数だけを与える。誤差の小さいところから削られるので、配分が自動で決まる
3. **目・口などの小片は別枠**: 顔の表面からわずかに浮かせて貼ってあるため、削りすぎると顔にめり込む。浮かせ幅（0.008〜0.012）より十分小さい許容誤差（0.002）で個別に簡略化する。lowpoly では触らない

> 参考: 標準の `gltf-transform simplify --ratio 0.04 --error 0.01` も試したところ、約 19,000 ポリゴンで止まり、走行姿勢の膝に目立つ潰れは出なかった。このモデルでは姿勢の考慮は「必須」ではなく保険で、独自スクリプトの実利は、全体での配分・小片の個別扱い・継ぎ目の結合によって、より少ないポリゴン数まで安全に下げられる点にある。

### 圧縮時の注意

- **meshopt は `--quantization-volume scene` を付ける**。既定（`mesh`）だとメッシュごとに量子化の範囲が変わり、その補正が逆バインド行列に入るため、**スキンがメッシュの数（24 個）に複製される**。`scene` なら 1 個のまま
- テクスチャは小さいのでリサイズ不要。WebP 化だけ行う

### 再現手順

```bash
# _procedural_lowpoly（10万ポリゴン / meshopt / 0.58MB）と _procedural_lowpoly_draco（Draco / 0.47MB）
node tools/skinSimplify.mjs procedural.glb p1.glb --target 100000 --error 0.004
npx gltf-transform webp    p1.glb p2.glb --quality 80
npx gltf-transform meshopt p2.glb procedural_lowpoly.glb --quantization-volume scene
npx gltf-transform draco   p2.glb procedural_lowpoly_draco.glb

# _procedural_lowpoly_ultra（1.5万ポリゴン / Draco / 0.22MB）
node tools/skinSimplify.mjs procedural.glb u1.glb --target 15000 --error 0.05 --patch-error 0.002
npx gltf-transform webp  u1.glb u2.glb --quality 85
npx gltf-transform draco u2.glb procedural_lowpoly_ultra.glb
```

`--error` はモデルのローカル単位（身長 約 4.4）での許容誤差。実際の誤差は lowpoly で 0.0013、ultra で 0.012 だった。

| 版 | ポリゴン | サイズ | 手法の要点 |
|---|---:|---:|---|
| procedural | 381,912 | 10.97 MB | — |
| procedural_lowpoly | 99,995 | 0.58 MB | 姿勢考慮の簡略化 + WebP + meshopt |
| procedural_lowpoly_draco | 99,995 | 0.47 MB | 姿勢考慮の簡略化 + WebP + Draco |
| **procedural_lowpoly_ultra** | **14,944** | **0.22 MB** | **姿勢考慮の簡略化（小片も個別に簡略化）+ WebP + Draco** |

### 別のモデルへの適用（大人バージョン）

`大人Babylonさん_procedural.glb`（61 ジョイント / アニメーション 8 / 本体 30 メッシュ ＋ 段ボール箱 / 429,762 ポリゴン / 12.43MB）にも同じ手順を使った。モデルが変わると調整が要る点:

- **許容誤差はモデルの単位に合わせる**。`--error` は絶対値なので、身長 約 4.4 のちび版の値をそのまま使うと、メートル単位（身長 1.62）のモデルでは緩すぎる。身長比で 0.004 → 0.0015、0.05 → 0.018 に直した
- **小片の許容誤差は「浮かせ幅」から決める**。目・口は顔から 0.0014〜0.0022 m しか浮いていないので、`--patch-error 0.0004`
- **姿勢は `--poses` でそのモデルのクリップから選ぶ**。深くしゃがむ `lift` と、肘を曲げて抱える `carry` を加えた。簡略化に渡せる属性は 32 個まで（姿勢 1 つで 3 個、UV で 2 個）なので、姿勢は最大 10 個
- **スキンの無い部品は触らない**。段ボール箱（74 ポリゴン）は `JOINTS_0` を持たないので、スクリプト側で対象から外した
- **Draco はアニメーションを圧縮しない**。クリップが 8 本あると、キーフレーム（回転は 32bit 浮動小数 ×4）がそのまま残って目立つ。回転のキーを 16bit の正規化整数に直してから Draco を掛ける（glTF 本体仕様の範囲内で、拡張は不要。精度は 1/32767 で、キーフレーム間引きの許容値 0.0001 より細かい）。meshopt は同じことを自動で行うので不要

```bash
POSES=run:0,run:0.25,run:0.5,run:0.75,wave:0.3,lift:0.3,lift:0.45,carry:0.5

# _procedural_lowpoly（10万ポリゴン / meshopt / 0.70MB）と _procedural_lowpoly_draco（Draco / 0.60MB）
node tools/skinSimplify.mjs adult.glb p1.glb --target 100000 --error 0.0015 --poses $POSES
npx gltf-transform webp    p1.glb p2.glb --quality 80
npx gltf-transform meshopt p2.glb adult_lowpoly.glb --quantization-volume scene
node tools/animQuantize.mjs p2.glb p3.glb
npx gltf-transform draco   p3.glb adult_lowpoly_draco.glb

# _procedural_lowpoly_ultra（1.5万ポリゴン / Draco / 0.34MB）
node tools/skinSimplify.mjs adult.glb u1.glb --target 15000 --error 0.018 --patch-error 0.0004 --poses $POSES
npx gltf-transform webp  u1.glb u2.glb --quality 85
node tools/animQuantize.mjs u2.glb u3.glb
npx gltf-transform draco u3.glb adult_lowpoly_ultra.glb
```

実際の誤差は lowpoly で 0.0003 m、ultra で 0.0024 m だった。

| 版 | ポリゴン | サイズ | 回転キーを 16bit にしない場合 |
|---|---:|---:|---:|
| adult procedural | 429,762 | 12.43 MB | — |
| adult procedural_lowpoly | 99,995 | 0.70 MB | （meshopt が自動で実施） |
| adult procedural_lowpoly_draco | 99,995 | 0.60 MB | 0.66 MB |
| **adult procedural_lowpoly_ultra** | **14,910** | **0.34 MB** | 0.40 MB |

**ultra の下限はアニメーションで決まる**。0.34MB の内訳は、アニメーション 約 0.19MB（キーフレーム 0.09MB ＋ チャンネルやアクセサの定義 JSON 0.10MB）、テクスチャ 0.03MB で、形状は 0.1MB 未満。ポリゴンをさらに減らしてもほとんど縮まない。もっと小さくしたい場合はアニメーション側を削る（`gltf-transform resample --tolerance 0.001` を足すと 0.31MB になることは確認したが、動きが変わるので採用していない。クリップの数を減らすのが最も効く）。

### 検証

バリデータ（エラー0・警告0）に加えて、**アニメーションの姿勢で描画して確認する**。バインド姿勢だけ見ても関節の潰れは分からない。走行の膝、手振りの肘と肩、握った指、横から見た目・口の小片のめり込みを確認した。大人バージョンでは、しゃがんで箱を持ち上げる姿勢と、箱を抱えた手元も確認した。

#### `tools/skinSimplify.mjs`
```js
// スキン付きモデル用の簡略化。
//   node skinSimplify.mjs in.glb out.glb --target 100000 --error 0.004 [--normal-deg 25] [--patch-error 0]
//
// 要点:
//  1. 位置・UV・スキンの重みが一致し、法線の向きが近い頂点だけを結合（継ぎ目で簡略化が止まるのを防ぐ）
//  2. アニメーションのいくつかの姿勢でスキニングした頂点位置を「属性」として簡略化に渡す
//     → バインド姿勢では真っ直ぐな袖や脚でも、曲がる関節まわりの頂点が残る
//  3. 全プリミティブを 1 回の簡略化にまとめる → ポリゴンの配分が誤差に応じて自動で決まる
//  4. テクスチャ付きの小片（目・口など）は別枠で、顔の表面から離れすぎない誤差に抑える
import { NodeIO } from '@gltf-transform/core';
import { ALL_EXTENSIONS } from '@gltf-transform/extensions';
import { prune, dedup } from '@gltf-transform/functions';
import { MeshoptSimplifier } from 'meshoptimizer';

const argv = process.argv.slice(2);
const [INPUT, OUT] = argv;
const opt = (name, def) => { const i = argv.indexOf('--' + name); return i < 0 ? def : argv[i + 1]; };
const TARGET = parseInt(opt('target', '100000'), 10);          // 目標の総三角形数
const ERROR = parseFloat(opt('error', '0.004'));               // 許容誤差（モデルのローカル単位）
const NORMAL_DEG = parseFloat(opt('normal-deg', '25'));        // この角度以内の法線は同じ頂点として結合
const PATCH_ERROR = parseFloat(opt('patch-error', '0'));       // テクスチャ付き小片の許容誤差（0 = 簡略化しない）
const POSES = opt('poses', 'run:0,run:0.25,run:0.5,run:0.75,wave:0.3,grip:0.5').split(',').map(s => s.split(':'));
const POSE_WEIGHT = 0.5, UV_WEIGHT = 0.5;

await MeshoptSimplifier.ready;
const io = new NodeIO().registerExtensions(ALL_EXTENSIONS);
const doc = await io.read(INPUT);
const root = doc.getRoot();

// ---- 4x4 行列（列優先）----
const mul = (a, b) => { const o = new Array(16).fill(0); for (let c = 0; c < 4; c++) for (let r = 0; r < 4; r++) for (let k = 0; k < 4; k++) o[c * 4 + r] += a[k * 4 + r] * b[c * 4 + k]; return o; };
function invert(m) {
  const a = [m.slice(0, 4), m.slice(4, 8), m.slice(8, 12), m.slice(12, 16)]; // 列ベクトル
  const M = [0, 1, 2, 3].map(r => [a[0][r], a[1][r], a[2][r], a[3][r], ...[0, 1, 2, 3].map(c => (c === r ? 1 : 0))]);
  for (let i = 0; i < 4; i++) {
    let p = i; for (let r = i + 1; r < 4; r++) if (Math.abs(M[r][i]) > Math.abs(M[p][i])) p = r;
    [M[i], M[p]] = [M[p], M[i]];
    const d = M[i][i]; for (let c = 0; c < 8; c++) M[i][c] /= d;
    for (let r = 0; r < 4; r++) if (r !== i) { const f = M[r][i]; for (let c = 0; c < 8; c++) M[r][c] -= f * M[i][c]; }
  }
  const o = new Array(16); for (let c = 0; c < 4; c++) for (let r = 0; r < 4; r++) o[c * 4 + r] = M[r][4 + c]; return o;
}

// ---- アニメーションの姿勢ごとのスキン行列 ----
const skin = root.listSkins()[0];
const joints = skin.listJoints();
const ibm = skin.getInverseBindMatrices().getArray();
const skeletonRoot = skin.getSkeleton() || joints[0];
const frameInv = skeletonRoot.getParentNode() ? invert(skeletonRoot.getParentNode().getWorldMatrix()) : null;
function skinMatrices() {
  return joints.map((j, k) => {
    let m = mul(j.getWorldMatrix(), Array.from(ibm.subarray(k * 16, k * 16 + 16)));
    if (frameInv) m = mul(frameInv, m);
    return m;
  });
}
function sample(sampler, t, size) {
  const times = sampler.getInput().getArray(), values = sampler.getOutput().getArray();
  let i = 0; while (i < times.length - 2 && times[i + 1] < t) i++;
  const t0 = times[i], t1 = times[Math.min(i + 1, times.length - 1)];
  const f = t1 > t0 ? Math.min(1, Math.max(0, (t - t0) / (t1 - t0))) : 0;
  const a = values.subarray(i * size, i * size + size), b = values.subarray((i + 1) * size, (i + 1) * size + size);
  let sign = 1;
  if (size === 4 && a[0] * b[0] + a[1] * b[1] + a[2] * b[2] + a[3] * b[3] < 0) sign = -1;
  const o = Array.from(a, (v, k) => v + (sign * b[k] - v) * f);
  if (size === 4) { const l = Math.hypot(...o); return o.map(v => v / l); }
  return o;
}
const saved = root.listNodes().map(n => [n, n.getTranslation(), n.getRotation(), n.getScale()]);
const restore = () => saved.forEach(([n, t, r, s]) => n.setTranslation(t).setRotation(r).setScale(s));
const restDev = Math.max(...skinMatrices().flatMap(m => m.map((v, i) => Math.abs(v - (i % 5 === 0 ? 1 : 0)))));
console.log(`joints ${joints.length}, rest-pose skin matrix deviation ${restDev.toExponential(2)}`);
const poseMatrices = POSES.map(([name, tn]) => {
  const anim = root.listAnimations().find(a => a.getName() === name);
  if (!anim) throw new Error('animation not found: ' + name);
  const duration = Math.max(...anim.listSamplers().map(s => s.getInput().getMax([])[0]));
  for (const ch of anim.listChannels()) {
    const node = ch.getTargetNode(), path = ch.getTargetPath();
    if (path === 'rotation') node.setRotation(sample(ch.getSampler(), tn * duration, 4));
    else if (path === 'translation') node.setTranslation(sample(ch.getSampler(), tn * duration, 3));
    else if (path === 'scale') node.setScale(sample(ch.getSampler(), tn * duration, 3));
  }
  const m = skinMatrices();
  restore();
  return m;
});
const K = poseMatrices.length, ASTRIDE = K * 3 + 2;

// ---- プリミティブごとに頂点を結合 ----
const cosT = Math.cos(NORMAL_DEG * Math.PI / 180);
const prims = [];
let srcTris = 0, srcVerts = 0;
let rigidTris = 0, rigidVerts = 0; // スキンの無い部品（小道具など）は元から軽いので触らない
for (const mesh of root.listMeshes()) for (const prim of mesh.listPrimitives()) {
  if (!prim.getAttribute('JOINTS_0')) { rigidTris += prim.getIndices().getCount() / 3; rigidVerts += prim.getAttribute('POSITION').getCount(); continue; }
  const pos = prim.getAttribute('POSITION').getArray();
  const hasNormal = !!prim.getAttribute('NORMAL'); // unlit の小片は法線を持たない
  const nor = hasNormal ? prim.getAttribute('NORMAL').getArray() : new Float32Array(pos.length).map((_, i) => (i % 3 === 2 ? 1 : 0));
  const uvAcc = prim.getAttribute('TEXCOORD_0'), uv = uvAcc ? uvAcc.getArray() : null;
  const jo = prim.getAttribute('JOINTS_0').getArray();
  const wAcc = prim.getAttribute('WEIGHTS_0');
  const we = new Float32Array(jo.length); for (let i = 0; i < jo.length / 4; i++) { const e = wAcc.getElement(i, []); we.set(e, i * 4); }
  const idx = prim.getIndices().getArray();
  const vc = pos.length / 3;
  srcTris += idx.length / 3; srcVerts += vc;

  const tol = 2e-5, groups = new Map(), remap = new Uint32Array(vc), rep = [], nsum = [];
  for (let i = 0; i < vc; i++) {
    let key = Math.round(pos[i * 3] / tol) + '_' + Math.round(pos[i * 3 + 1] / tol) + '_' + Math.round(pos[i * 3 + 2] / tol);
    if (uv) key += '|' + Math.round(uv[i * 2] * 1e4) + '_' + Math.round(uv[i * 2 + 1] * 1e4);
    for (let k = 0; k < 4; k++) if (we[i * 4 + k] > 0) key += '|' + jo[i * 4 + k] + ':' + Math.round(we[i * 4 + k] * 1e3);
    let list = groups.get(key); if (!list) groups.set(key, list = []);
    let hit = -1;
    for (const n of list) { const r = rep[n]; if (nor[r * 3] * nor[i * 3] + nor[r * 3 + 1] * nor[i * 3 + 1] + nor[r * 3 + 2] * nor[i * 3 + 2] >= cosT) { hit = n; break; } }
    if (hit < 0) { hit = rep.length; rep.push(i); nsum.push([0, 0, 0]); list.push(hit); }
    nsum[hit][0] += nor[i * 3]; nsum[hit][1] += nor[i * 3 + 1]; nsum[hit][2] += nor[i * 3 + 2];
    remap[i] = hit;
  }
  const wc = rep.length;
  const P = new Float32Array(wc * 3), N = new Float32Array(wc * 3), U = uv ? new Float32Array(wc * 2) : null;
  const J = new Uint8Array(wc * 4), W = new Float32Array(wc * 4), A = new Float32Array(wc * ASTRIDE);
  for (let n = 0; n < wc; n++) {
    const o = rep[n];
    P.set(pos.subarray(o * 3, o * 3 + 3), n * 3);
    const l = Math.hypot(...nsum[n]) || 1; N.set(nsum[n].map(v => v / l), n * 3);
    if (U) U.set(uv.subarray(o * 2, o * 2 + 2), n * 2);
    J.set(jo.subarray(o * 4, o * 4 + 4), n * 4); W.set(we.subarray(o * 4, o * 4 + 4), n * 4);
    const x = P[n * 3], y = P[n * 3 + 1], z = P[n * 3 + 2];
    for (let p = 0; p < K; p++) {
      let px = 0, py = 0, pz = 0;
      for (let k = 0; k < 4; k++) {
        const w = W[n * 4 + k]; if (!w) continue;
        const m = poseMatrices[p][J[n * 4 + k]];
        px += w * (m[0] * x + m[4] * y + m[8] * z + m[12]);
        py += w * (m[1] * x + m[5] * y + m[9] * z + m[13]);
        pz += w * (m[2] * x + m[6] * y + m[10] * z + m[14]);
      }
      A[n * ASTRIDE + p * 3] = px; A[n * ASTRIDE + p * 3 + 1] = py; A[n * ASTRIDE + p * 3 + 2] = pz;
    }
    if (U) { A[n * ASTRIDE + K * 3] = U[n * 2]; A[n * ASTRIDE + K * 3 + 1] = U[n * 2 + 1]; }
  }
  const I = new Uint32Array(idx.length); for (let i = 0; i < idx.length; i++) I[i] = remap[idx[i]];
  // 結合でつぶれた三角形を除く
  const keep = []; for (let f = 0; f < I.length; f += 3) if (I[f] !== I[f + 1] && I[f + 1] !== I[f + 2] && I[f] !== I[f + 2]) keep.push(I[f], I[f + 1], I[f + 2]);
  prims.push({ mesh, prim, wc, P, N, U, J, W, A, I: new Uint32Array(keep), patch: !!uv, hasNormal });
}

// ---- 簡略化 ----
function simplify(group, targetTris, error) {
  let vTotal = 0, iTotal = 0;
  for (const g of group) { g.vStart = vTotal; vTotal += g.wc; iTotal += g.I.length; }
  const P = new Float32Array(vTotal * 3), A = new Float32Array(vTotal * ASTRIDE), I = new Uint32Array(iTotal);
  let io2 = 0;
  for (const g of group) { P.set(g.P, g.vStart * 3); A.set(g.A, g.vStart * ASTRIDE); for (let i = 0; i < g.I.length; i++) I[io2++] = g.I[i] + g.vStart; }
  // 属性はスケーリングされないので、位置と同じ尺度（メッシュの大きさ = 1）に合わせる
  const scale = MeshoptSimplifier.getScale(P, 3);
  for (let v = 0; v < vTotal; v++) for (let k = 0; k < K * 3; k++) A[v * ASTRIDE + k] /= scale;
  const weights = [...new Array(K * 3).fill(POSE_WEIGHT), UV_WEIGHT, UV_WEIGHT];
  let t = Math.max(0, Math.min(targetTris * 3, I.length)); t -= t % 3;
  const [dst, err] = MeshoptSimplifier.simplifyWithAttributes(I, P, 3, A, ASTRIDE, weights, null, t, error, ['ErrorAbsolute']);
  for (const g of group) g.out = [];
  let gi = 0;
  for (let f = 0; f < dst.length; f += 3) {
    while (dst[f] >= group[gi].vStart + group[gi].wc) gi++;
    while (dst[f] < group[gi].vStart) gi--;
    const g = group[gi]; g.out.push(dst[f] - g.vStart, dst[f + 1] - g.vStart, dst[f + 2] - g.vStart);
  }
  return [dst.length / 3, err];
}
const body = prims.filter(p => !p.patch), patches = prims.filter(p => p.patch);
let patchTris = patches.reduce((s, p) => s + p.I.length / 3, 0);
if (PATCH_ERROR > 0) { const [n, e] = simplify(patches, 0, PATCH_ERROR); console.log(`patches: ${patchTris} -> ${n} tris (error ${e.toFixed(5)})`); patchTris = n; }
else for (const p of patches) p.out = Array.from(p.I);
const weldedTris = body.reduce((s, p) => s + p.I.length / 3, 0), weldedVerts = body.reduce((s, p) => s + p.wc, 0);
const [bodyTris, bodyErr] = simplify(body, TARGET - patchTris - rigidTris, ERROR);
console.log(`source ${srcTris} tris / ${srcVerts} verts; welded body ${weldedTris} tris / ${weldedVerts} verts`);
console.log(`body: -> ${bodyTris} tris (error ${bodyErr.toFixed(5)}); total ${bodyTris + patchTris + rigidTris} tris`);

// ---- 書き戻し ----
const buffer = root.listBuffers()[0];
let outVerts = rigidVerts;
for (const g of prims) {
  if (!g.out.length) { // 部品ごと消えたメッシュはノードごと外す
    for (const node of root.listNodes()) if (node.getMesh() === g.mesh) node.dispose();
    g.mesh.dispose(); console.log('removed empty mesh:', g.mesh.getName()); continue;
  }
  const map = new Map(), order = [];
  const fi = g.out.map(v => { let n = map.get(v); if (n === undefined) { n = order.length; map.set(v, n); order.push(v); } return n; });
  const pick = (src, size, Type) => { const o = new Type(order.length * size); order.forEach((v, n) => { for (let k = 0; k < size; k++) o[n * size + k] = src[v * size + k]; }); return o; };
  const acc = (type, array) => doc.createAccessor().setType(type).setBuffer(buffer).setArray(array);
  g.prim.setAttribute('POSITION', acc('VEC3', pick(g.P, 3, Float32Array)));
  if (g.hasNormal) g.prim.setAttribute('NORMAL', acc('VEC3', pick(g.N, 3, Float32Array)));
  if (g.U) g.prim.setAttribute('TEXCOORD_0', acc('VEC2', pick(g.U, 2, Float32Array)));
  g.prim.setAttribute('JOINTS_0', acc('VEC4', pick(g.J, 4, Uint8Array)));
  g.prim.setAttribute('WEIGHTS_0', acc('VEC4', pick(g.W, 4, Float32Array)));
  g.prim.setIndices(acc('SCALAR', order.length > 65535 ? new Uint32Array(fi) : new Uint16Array(fi)));
  outVerts += order.length;
}
await doc.transform(prune(), dedup());
await io.write(OUT, doc);
console.log(`wrote ${OUT}: ${bodyTris + patchTris + rigidTris} tris / ${outVerts} verts`);
```

#### `tools/animQuantize.mjs`
```js
// アニメーションの回転（クォータニオン）を 32bit 浮動小数 → 16bit 正規化整数にする（glTF 本体仕様の範囲内。拡張不要）
//   node animQuantize.mjs in.glb out.glb
import { NodeIO } from '@gltf-transform/core';
import { ALL_EXTENSIONS } from '@gltf-transform/extensions';
const [INPUT, OUT] = process.argv.slice(2);
const io = new NodeIO().registerExtensions(ALL_EXTENSIONS);
const doc = await io.read(INPUT);
const done = new Set();
let before = 0, after = 0;
for (const anim of doc.getRoot().listAnimations()) for (const ch of anim.listChannels()) {
  if (ch.getTargetPath() !== 'rotation') continue;
  const acc = ch.getSampler().getOutput();
  if (done.has(acc) || acc.getComponentType() !== 5126) continue;
  done.add(acc);
  const src = acc.getArray(), dst = new Int16Array(src.length);
  for (let i = 0; i < src.length; i++) dst[i] = Math.round(Math.max(-1, Math.min(1, src[i])) * 32767);
  before += src.byteLength; after += dst.byteLength;
  acc.setArray(dst).setNormalized(true);
}
await io.write(OUT, doc);
console.log(`rotation outputs: ${done.size} accessors, ${before} -> ${after} bytes`);
```
