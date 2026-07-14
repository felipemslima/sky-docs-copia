# Como contribuir

## Rodando localmente

```bash
pip install -r requirements.txt
mkdocs serve
```

Abre em `http://127.0.0.1:8000`, recarrega sozinho a cada save.

## Publicando

Merge em `main` dispara a Action (`.github/workflows/deploy.yml`), que builda e publica em GitHub Pages automaticamente. Não precisa rodar `mkdocs gh-deploy` manual.

## Se você é humano

1. Crie a página em `docs/`, na subpasta certa (hardware, software, voo, decisoes).
2. Adicione a página em `nav:` no `mkdocs.yml` — página que não está no nav não aparece no menu (fica órfã, só acessível por link direto).
3. Abra PR. Revisão por alguém que conhece o assunto antes de mergear.

## Se você é uma IA/agente

Leia **[AGENTS.md](https://github.com/felipemslima/sky-docs-copia/blob/main/AGENTS.md)** na raiz do repo primeiro. Não é opcional — a maior parte do conteúdo deste repo vai ser escrita por IA, e as regras de lá existem justamente pra esse conteúdo não apodrecer como aconteceu na pasta `docs/` do `sky_ws2`.
