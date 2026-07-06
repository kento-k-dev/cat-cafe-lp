# cat-cafe-lp

猫カフェ向けのスクロール連動LP（プロトタイプ）。
Three.js + GSAP ScrollTrigger で、フォトリアルな3D猫がスクロールに合わせて各セクションを歩行・ジャンプで移動します。

- `index.html` + `cat.glb`（同梱の3Dモデル）で動作
- 猫モデルは GLB（Draco圧縮 + WebPテクスチャ、約7.7MB）
- 歩行はモデル付属のウォークサイクルアニメーションを再生
- レスポンシブ対応

## 3Dモデルのクレジット

["Cat named Maggie"](https://sketchfab.com/3d-models/cat-named-maggie-7a078f6d97c748e3b19a042d71e2f012) by chambersu1996 — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
（2匹のうち茶トラ1匹を抽出し、Draco/WebPで軽量化して使用。フッターにも表記あり）

## 調整ポイント

`index.html` 内の `CONFIG` オブジェクトで調整できます。

| やりたいこと | 変更箇所 |
| --- | --- |
| 猫のサイズ | `CONFIG.MODEL.HEIGHT`（全体倍率は `CAT_SCALE`） |
| 静止時の体の向き | `CONFIG.MODEL.YAW_REST_TILT` |
| 歩行アニメの速さ | `CONFIG.MODEL.WALK_TIMESCALE` |
| 移動時間・ジャンプの高さ | `CONFIG.WALK_DUR` / `JUMP_DUR` / `JUMP_HEIGHT` |
| walk↔jumpの切替距離 | `CONFIG.JUMP_DISTANCE` |
| 各セクションの移動先 | `CONFIG.POSITIONS_DESKTOP` |
| スマホ時の移動先・サイズ | `CONFIG.POSITIONS_MOBILE` / `MOBILE_SCALE` |
| セクション到着後の状態 | `CONFIG.SECTION_REST`（idle / sleep / attention） |
| しっぽの揺れ | `CONFIG.TAIL_SPEED` / `TAIL_AMP` |
| 影の位置 | `CONFIG.MODEL.FEET_OFFSET` |

モデルの向きはローカル +Z が正面（ボーン実測済み）。
ブラウザのコンソールで `window.__cat` から catGroup / mixer / ボーンにアクセスできます（調整用）。

## ローカル確認

GLBをfetchするため、ローカルサーバー経由で開いてください。

```bash
python3 -m http.server 8000
# → http://localhost:8000
```
