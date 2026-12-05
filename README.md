# 著作権申請アプリ（Chosakuken Shinsei App）

YouTubeで他人の曲を使うときの著作権の許諾確認を、使い方のパターンごとに進めるためのアプリです。

- 本番URL: https://chosakuken-shinsei-app.vercel.app
- 静的サイトです（`index.html` だけで動作します）。Vercel にそのままデプロイできます。
- 案件データは、使う人の端末のブラウザ内（localStorage）にだけ保存され、サーバーには送られません。
- 使い方のパターンは7種類（原曲音源そのまま／カバー／他人の伴奏／歌詞掲載・翻訳／MV切り抜き／Shorts・配信／収益化・企業案件）。権利の地図、3段階の判定、問い合わせ文の下書き生成、案件の進捗管理（未申請／申請中／許可／不許可／Content ID対応）ができます。
- 例として George Michael「One More Try」の案件が入っています（JASRAC作品コードは要最終確認と明記）。
- 判定は一般的な目安です。曲ごとの最終確認は JASRAC 作品データベース（J-WID）など公式の情報で行ってください。

Muse 上の試作（Space: chosakuken-shinsei-app）とは保存先が異なります。今後の修正は両方に反映させる必要があります。
