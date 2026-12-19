# Correção monetária

Site estático (HTML, CSS e JavaScript puros, sem build). A pessoa escolhe o mês do pagamento, vê o valor corrigido e paga por Pix (QR Code ou copia e cola).

## Regras de cálculo

- Dívida de R$ 150,00, com início em dezembro de 2025.
- Correção monetária simples de 1,5% ao mês, por mês completo.
- Pagando em dezembro de 2025 não há correção; cada mês seguinte soma 1,5%.

## Onde mudar os dados

No `index.html`, no começo do bloco `<script>`:

- `VALOR`: valor da dívida
- `TAXA`: taxa mensal (0.015 = 1,5%)
- `INICIO`: mês inicial `[ano, mês, dia]`
- `PIX_BASE`: código Pix copia e cola sem valor e sem o CRC final (termina em `6304`). O valor e o CRC são calculados pela página.

## Publicar

1. Crie um repositório no GitHub (de preferência **privado**, porque a chave Pix fica no código) e envie estes arquivos.
2. Na Vercel: Add New > Project > importe o repositório.
3. Framework Preset: **Other**. Deixe Build Command e Output Directory vazios e clique em Deploy.

Cada `git push` na branch principal gera um novo deploy automaticamente.

## Observação

A página não confirma o pagamento. Para isso seria preciso um gateway ou a API Pix do banco.
