# Consciência Negra — Site estático

**Descrição curta:** Site educativo de 3 páginas sobre Consciência Negra (História; Personalidades; Desafios e Ações). Implementado com HTML, CSS e JavaScript (sem frameworks). Publicação sugerida via GitHub Pages.

## Links (sua publicação)
- **Repositório:** (substitua com seu repositório público)
- **Site (GitHub Pages):** (substitua com a URL do GitHub Pages)

## Conteúdo das páginas
- **index.html** — História e contexto (Zumbi dos Palmares, Lei 10.639/2003, datas).
- **personalidades.html** — Mini-biografias e filtros por área (arte, política, ciência, esporte).
- **acoes.html** — Desafios (racismo estrutural) e ações / links úteis.

## Tecnologias
- HTML5 semântico (header, nav, main, section, article, footer)
- CSS modular (css/style.css) com animações, transições e responsividade
- JavaScript (js/main.js) para interações acessíveis (tema, filtro)

## Estrutura de pastas
```
/ (raiz)
  index.html
  personalidades.html
  acoes.html
  README.md
  css/style.css
  js/main.js
  images/*.svg
```

## Acessibilidade aplicada
- Landmarks semânticos: header, nav, main, footer, article, section.
- Foco visível com :focus-visible e outline.
- Contraste reforçado (tema claro e escuro).
- aria-labels e aria-controls onde necessário.
- Tabindex em cards para navegação por teclado.

## Performance e otimizações
- Imagens em SVG (vagas e pequenas) para leveza.
- loading="lazy" em imagens que aparecem abaixo da dobra.
- CSS e SVG compactos para rápido carregamento.

## Como rodar localmente
1. Clone o repositório.
2. Abra `index.html` em um navegador moderno.
3. (Opcional) Use Live Server ou `python -m http.server` na pasta para testar rotas relativas.

## Créditos e licenças
- Imagens: SVGs criadas para o projeto (sem licença externa).
- Fontes: uso de fontes do sistema (sem dependências externas).
- Material de referência:
  - Lei 10.639/2003 (Planalto). https://www.planalto.gov.br/ccivil_03/leis/2003/l10.639.htm
  - Ministério da Educação — nota sobre a Lei 10.639 (GOV.BR).
  - Artigos sobre Zumbi dos Palmares (Wikipédia / Britannica).
  - Notícias e análises sobre o Dia da Consciência Negra (The Guardian).
  - Dados e análises sobre desigualdade racial (IBGE).
  (links acima são exemplos — inclua os links finais usados quando publicar)

## Referências (sugestões)
- https://www.planalto.gov.br/ccivil_03/leis/2003/l10.639.htm
- https://pt.wikipedia.org/wiki/Zumbi_dos_Palmares
- https://www.gov.br/mec/pt-br/assuntos/noticias/2025/janeiro/lei-no-10-639-2003-completa-22-anos-de-promulgacao
- https://agenciadenoticias.ibge.gov.br/
- https://www.theguardian.com/world/2024/nov/20/brazil-black-consciousness-day

## Checklist de entrega
- [x] 3 páginas com conteúdo, imagens (alt) e efeitos.
- [x] Navegação funcional entre páginas.
- [x] Responsivo (breakpoint <= 480px) e mobile-friendly.
- [x] Acessibilidade básica aplicada.
- [x] Imagens otimizadas / lazy loading.
- [x] README completo com referências.

## Observações finais
- Para publicar no GitHub Pages, crie um repositório público, envie os arquivos (index.html na raiz) e ative Pages em Settings → Pages → Source: Branch `main` → / (root). Após deploy, a URL será `https://<usuario>.github.io/<nome-do-repo>/`.
- Substitua os placeholders de links no README pelo link real do repositório e do site publicado.
