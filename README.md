# バーンスリー シダ フラクタル

Barnsley のシダを IFS アフィン変換 4 関数によるカオスゲーム法で Canvas (600×800) に 100,000 点描画。
プリセット 4 種（標準/葉広/細長/変種）、配色 4 種（緑/紅葉/青/モノクロ）切替対応。
確率 p1〜p3 と点数をスライダ調整可能。requestAnimationFrame で段階描画しブラウザを止めない。
PNG 書出（canvas.toDataURL + 一時 anchor download）対応。プリセット選択は localStorage に保存。
外部 API なし、Tailwind CDN のみ、商標含まず。
