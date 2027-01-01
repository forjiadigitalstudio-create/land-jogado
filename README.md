# Jogadô Training — Domine os Dois Pés

Página de vendas do produto Hotmart **Jogadô Training — Domine os Dois Pés**.

## Produto
- Hotmart: https://go.hotmart.com/W108827501E
- Checkout: https://pay.hotmart.com/W108827501E?sck=HOTMART_PRODUCT_PAGE&off=6hcez7ju&hotfeature=32
- Preço: R$ 57,00 à vista ou 12x de R$ 5,89
- Garantia: 7 dias
- Conteúdo: 20 aulas práticas, PDFs complementares, planilhas de treinamento e ferramentas de evolução

## Arquivos
- `index.html` — página de vendas em arquivo único.
- `videos/` — os vídeos servidos pela própria hospedagem (Hostinger). Não ficam no GitHub, porque são pesados.
  - `Jogado-Hero-16x9.mp4` — abertura horizontal, logo abaixo do título
  - `Jogado-Video1-Ambidestria.mp4`, `Jogado-Video2-Agilidade-Circuito.mp4`, `Jogado-Video3-Pliometria-Forca.mp4` — demonstrações da seção "Treino de verdade"
- `.htaccess` — cache dos vídeos na Hostinger.

## Subir na Hostinger
1. hPanel → Arquivos → Gerenciador de Arquivos → pasta do site (ex.: `public_html` ou a pasta do subdomínio).
2. Envie `index.html` e `.htaccess`.
3. Na pasta `videos`, envie os 4 MP4 com os nomes acima, iguais aos que vieram (maiúsculas contam).
4. Abra o site no celular e confira o VSL e as 3 demonstrações.

## Publicação sugerida
1. Criar um repositório no GitHub, por exemplo `jogado-training`.
2. Enviar `index.html` e este `README.md` para a branch `main`.
3. Ativar GitHub Pages em Settings → Pages → Deploy from a branch → `main` / root.
4. Usar o domínio final nas campanhas com UTMs.

## Observação
Não incluir chaves, tokens ou dados pessoais neste repositório. A página apenas direciona o visitante para o checkout oficial da Hotmart.
