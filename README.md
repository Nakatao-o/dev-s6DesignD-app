# 団地おさんぽマップ（Web版プロトタイプ）

千葉工業大学「情報デザイン応用論及び演習（Civic Loop）」D班のプロトタイプです。
稲毛海岸駅周辺の団地と、そのまわりの公園・学校・お店を、冊子と同じ構成で見られるWebマップです。

- `index.html` … アプリ本体（HTML/CSS/JSの1ファイル）
- `img/` … 現地で撮影した写真（位置情報などのEXIFは削除済み）

- `docs/minna-osanpo.md` … 「みんなのおさんぽ」（写真投稿・いいね・お気に入り）の設計メモ

GitHub Pages（Settings → Pages → Branch: `main` / `(root)`）で公開すると、ブラウザから閲覧できます。

## 手元での確認

`index.html` を直接開くより、ローカルサーバーで開くほうが確実です。

```sh
python3 -m http.server 8000
# → http://localhost:8000/            一般向け
# → http://localhost:8000/?staff#minna 運営モード（冊子に採用・非表示）
```

「みんなのおさんぽ」の投稿・いいね・お気に入りは、いまはその端末のブラウザ内（localStorage）にだけ保存されます。
