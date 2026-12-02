# Estante de Leituras

Estante virtual de livros: capas, anotações e citações com página, já formatadas em ABNT
(referências pela NBR 6023:2018 e citações pela NBR 10520:2023) para copiar direto no artigo.

- Funciona no navegador do celular (Android e iPhone) e do computador, e pode ser instalada como app.
- Cada pessoa tem a própria estante, guardada só no próprio aparelho (IndexedDB). Não há login nem servidor.
- Backup: "Fazer backup" exporta um arquivo .json com livros e capas; "Restaurar backup" importa em outro aparelho.
- Funciona sem internet depois do primeiro acesso (service worker).

## Arquivos
- `index.html`: o app inteiro (HTML, CSS e JavaScript).
- `manifest.webmanifest` e `icons/`: dados para instalar como app.
- `sw.js`: guarda o app no aparelho para uso offline. Ao publicar uma versão nova, troque `VERSION` em `sw.js`.

## Publicar
Hospedado como site estático (GitHub Pages). Não há etapa de build.
