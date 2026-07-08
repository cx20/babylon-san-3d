# SKILL: glTF/GLB モデルのローポリ化＋テクスチャ圧縮による軽量化

大きな glTF/GLB モデル（本件では約37MB）を、**見た目をほぼ維持したまま大幅に軽量化**するための手法・手順・落とし穴をまとめたもの。
本件では最終的に **37MB → 0.54MB（約1/68）** を、UV崩れなし・バリデーションエラー0で達成した。

- 対象: 静的モデル（スキン・アニメーションなし）、1メッシュ / 1マテリアル / PBRテクスチャ3枚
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
