# sky-docs-copia

Cópia pessoal de [`SkyRats/sky-docs`](https://github.com/SkyRats/sky-docs) — base de conhecimento da equipe SkyRats. Site gerado com [MkDocs](https://www.mkdocs.org/) + [Material](https://squidfunk.github.io/mkdocs-material/), publicado em GitHub Pages via GitHub Actions.

**Site publicado:** https://felipemslima.github.io/sky-docs-copia/ (ativo após o primeiro deploy — ver abaixo)

## Rodando localmente

```bash
pip install -r requirements.txt
mkdocs serve
```

## Publicando

Push/merge em `main` dispara `.github/workflows/deploy.yml`, que builda e publica sozinho na branch `gh-pages`.

**Primeira vez only:** depois do primeiro push, ir em Settings → Pages do repo no GitHub e apontar "Source" pra branch `gh-pages` (a Action cria essa branch no primeiro run, mas o GitHub não liga Pages nela automaticamente).

## Contribuindo

Ver [docs/contribuindo.md](docs/contribuindo.md).

Se você é um agente de IA editando este repo, leia **[AGENTS.md](AGENTS.md)** primeiro — não é opcional.
