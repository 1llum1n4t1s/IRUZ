# 製品ページと更新配信の境界

製品ページの生成先は `../vps-web/lp/iruz/`、編集元は `../vps-web/tools/lp/templates/`。Cloudflare の中継設定は `../vps-web/deploy/lp-gateways/iruz/` に置く。中継 Worker は `/`、`/index.html`、`/robots.txt`、`/sitemap.xml` と共通の `/common.css` を、`LP_CONTENT` service binding 経由で `vps-web-lp` の Static Assets から取得する。GET / HEAD に対応し、これらのパスへの他のメソッドは 405 を返す。

`iruz.kagayoi.com` のその他のパスは `fetch(request)` で既存 origin へ委譲し、R2 の更新ファイルなどを引き続き配信する。単一ホストで案内ページと Velopack 配信を両立できる一方、更新ファイルの Range、条件付き要求、Content-Type を壊さないよう中継 Worker では加工しない。配信手順は [release-process.md](../agents/release-process.md) を参照する。

