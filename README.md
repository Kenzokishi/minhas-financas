# Minhas finanças

App de controle financeiro pessoal num arquivo só: lança receitas e gastos, define limite por categoria e mostra para onde o dinheiro está indo no mês, sem cadastro e sem servidor.

**[Abrir a demo](https://kenzokishi.github.io/minhas-financas/)** · licença MIT

<img src="docs/desktop.jpg" alt="Painel do mês com saldo, gráfico de rosca por categoria, orçamento e gastos por dia" width="100%">

<p align="center"><img src="docs/mobile.jpg" alt="O app no celular" width="300"></p>

## O que ele faz

- **Saldo do mês com projeção:** no ritmo atual de gastos, mostra quanto você vai ter gastado no fim do mês e quanto vai sobrar ou faltar.
- **Para onde foi o dinheiro:** gráfico de rosca por categoria, com percentual e valor.
- **Orçamento por categoria:** limites editáveis e alerta de quanto passou do limite.
- **Gastos por dia:** barras diárias com a média ideal por dia em linha tracejada.
- **O que chama atenção:** a categoria que mais mudou em relação ao mês anterior.
- **Lançamentos:** incluir, editar, excluir, navegar entre meses e copiar tudo como CSV para colar numa planilha.
- Abre com lançamentos de exemplo, que somem com um clique.

## Como funciona

HTML, CSS e JavaScript puros, sem framework e sem build. Os dados ficam salvos no próprio navegador (`localStorage`). Quando o app roda dentro do Claude, ele usa o armazenamento do usuário para sincronizar entre aparelhos e, fora dele, volta sozinho para o navegador.

## Rodar

Abra o `index.html` no navegador ou publique a pasta no GitHub Pages ou no Netlify.

> Os valores dos prints são os lançamentos de exemplo do próprio app, não dados reais.
