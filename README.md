# cat-cafe-lp

猫カフェ向けのスクロール連動LP（プロトタイプ）。
Three.js + GSAP ScrollTrigger で、3Dの猫がスクロールに合わせて各セクションを移動します。

- 1ファイル完結（`index.html`）
- 外部画像・外部3Dモデル不使用（猫は基本ジオメトリで生成）
- レスポンシブ対応

## 調整ポイント

`index.html` 内の `CONFIG` オブジェクトで調整できます。

| やりたいこと | 変更箇所 |
| --- | --- |
| 猫のサイズ | `CONFIG.CAT_SCALE` |
| 猫の色 | `CONFIG.COLORS` |
| 毛並みの細かさ・凹凸 | `CONFIG.FUR`（STREAKS / BUMP） |
| 各セクションの移動先 | `CONFIG.POSITIONS_DESKTOP` |
| スマホ時の移動先・サイズ | `CONFIG.POSITIONS_MOBILE` / `CONFIG.MOBILE_SCALE` |
| 歩行・ジャンプの速さ | `CONFIG.WALK_DUR` / `WALK_TEMPO` / `JUMP_DUR` / `JUMP_HEIGHT` |
| ポーズ（座る/歩く/跳ぶ/寝る等）の姿勢・関節角度 | `POSES` / `POSE_NEUTRAL` |
| セクション到着後のポーズ | `CONFIG.SECTION_REST` |
| カメラ位置 | `CONFIG.CAMERA` |

## ローカル確認

`index.html` をブラウザで開くだけです。
