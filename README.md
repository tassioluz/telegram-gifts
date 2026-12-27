# Presentes do Telegram — catálogo

Site estático (pt-BR) com todas as coleções de Presentes colecionáveis (NFT) do Telegram: modelos, fundos, símbolos, raridade, imagens/animações, preço mínimo e tiragem.

- Build: `python3 build.py` (requer Pillow) → gera `docs/` (servido pelo GitHub Pages).
- `python3 build.py render` re-renderiza a partir de `docs/data.json` sem baixar nada.
- Donos dos primeiros presentes: `python3 scrape_owners.py` (ou `python3 scrape_owners.py <slug> …` para coleções específicas).
- Atualização diária: `.github/workflows/rebuild.yml` reconstrói o catálogo com `build.py`, busca donos só das coleções que ainda não têm `docs/o/<slug>.json` e faz commit em `docs/`. Também pode ser disparado manualmente (`workflow_dispatch`). Não usa secrets além do `GITHUB_TOKEN` padrão.

Fontes públicas, sem chave de API: api.changes.tg / cdn.changes.tg (dados, PNG, Lottie), portal-market.com (floor em TON), t.me/nft (tiragem). Projeto não oficial.
