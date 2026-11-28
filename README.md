# Responsive Web Playground

Landing page de estudo em HTML e CSS, com o tema fictício Wide Coverage. O projeto explora composição, tipografia, navegação por seções e adaptação para diferentes larguras de tela.

## Escopo

- Página estática com hero, etapas de uso e links internos.
- CSS puro e fonte Poppins carregada pelo Google Fonts.
- Link para pular ao conteúdo e estilos de foco para navegação por teclado.

O conteúdo demonstra uma interface: não há busca de corridas, cadastro, autenticação ou envio de formulário.

## Executar localmente

Abra `index.html` no navegador ou use Python:

```bash
python -m http.server 8080
```

Abra `http://localhost:8080/`. Não há dependências npm ou etapa de build.

## Validação

Com Node.js 22 ou superior:

```bash
node scripts/check-static.mjs index.html
```

O comando confere referências locais e destinos dos links internos; também roda no GitHub Actions. A revisão visual deve cobrir celular, computador, ampliação de texto e navegação pelo teclado. Sem acesso ao Google Fonts, a página usa a fonte de fallback definida no CSS.

## Estrutura

```text
index.html  Conteúdo e navegação
styles.css  Layout e responsividade
img/        Ilustração da página
```

## Licença

[MIT](LICENSE).
