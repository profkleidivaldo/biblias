# Bíblia Sagrada

O app é autossuficiente: os textos ficam na pasta `data/`.

## Publicar
Envie **todos os arquivos, incluindo a pasta `data/`**, para a hospedagem (GitHub Pages, Netlify etc.).

## Testar no computador
Abrir o `index.html` com duplo clique não funciona. Na pasta do projeto rode:

    python -m http.server 8000

e acesse http://localhost:8000

## Atualizar um texto
Cada `data/<versão>.json` é uma lista: livro > capítulo > versículos.
Depois de alterar, mude `biblia-versoes-v2` para `v3` no `index.html` e no `sw.js`, para os aparelhos baixarem de novo.

## Direitos
Várias traduções (NVI, NVT, NTLH, NAA, ARA, entre outras) são protegidas. Para publicar o app abertamente, é preciso autorização dos editores.
