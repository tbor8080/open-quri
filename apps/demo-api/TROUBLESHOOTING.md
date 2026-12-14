# トラブルシューティング
## codespaceで動くが、devcontainerのローカル環境で動かない。
> pnpm devを実行してもChromeで表示できない。APIサーバは動作しており、フロントエンドの疎通ができていないようだった。  
> curlを実行すると、疎通できていた。できないのは、ブラウザのみ。  
> 仮説を立てて、起動時のホスト名の変化から発生源（dev.sh）を特定できたので、調査を進めた。結果、pnpmの起動時にホスト名がなく、コードスペース以外の設定がないことが原因でポートフォワードのプロキシ設定が動作しないようで、ローカル用にhostを追加し、解消した。
```bash
# ローカルVS Codeのdevcontainerで起動する場合：
pnpm dev:local
# Codespacesで起動する場合：
pnpm dev
```
## 変更したファイル
```text
package.json
dev.sh
.gitignore
```
### package.json
```json
{
  ...
  "scripts": {
    "dev": "./scripts/dev.sh",
    "dev:local": "./scripts/dev.sh local",
    ...
  },
  ...
}
```
### dev.sh
```bash
# ...　最後の行にあるpnpmの呼び出しに、hostを追加する。codespaceに影響なし
[ "${1:-}" = "local" ] && host="--host 127.0.0.1" || host=""
VITE_API_BASE_URL="$API_BASE_URL" pnpm --filter learning-app dev --port "$LEARNING_APP_PORT" --strictPort $host
```