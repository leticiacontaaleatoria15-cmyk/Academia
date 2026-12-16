# Projeto — Site da Academia Corpo & Força
HTML5 + CSS + Bootstrap 5 — CANES Digital Solutions

## 1. Planejamento

### 1.1 Cliente
- Segmento: academia / fitness (musculação, funcional e aulas coletivas).
- Nome fictício: Academia Corpo & Força.
- Público-alvo: homens e mulheres de 18 a 55 anos, do bairro e arredores —
  iniciantes que querem começar e praticantes que buscam acompanhamento.
  A maioria acessa pelo celular, muitas vezes fora de casa.
- Objetivo: apresentar a academia, mostrar planos e horários com clareza,
  gerar contato (aula experimental gratuita) e servir de base para o back-end.

### 1.2 Mapa do site

        index.html  (início)
             |
    +--------+--------+
    |                 |
 sobre.html       contato.html

| Página       | Conteúdo                                                        | Ligações                                  |
|--------------|-----------------------------------------------------------------|-------------------------------------------|
| index.html   | carousel, apresentação, cards de modalidades, faixa de destaque, accordion de dúvidas | navbar → sobre/contato; âncora #modalidades |
| sobre.html   | história, estrutura, equipe, tabela de horários e planos, vídeo  | navbar → index/contato; CTA → contato      |
| contato.html | formulário de aula experimental, dados de contato, mapa, horários| navbar → index/sobre; mailto e WhatsApp    |

### 1.3 Wireframe da página inicial

+---------------------------------------------------------+
| [LOGO]  Início  Sobre  Contato            [Matricule-se]|  navbar fixa
+---------------------------------------------------------+
|        CAROUSEL (3 slides, imagem + título)             |  ~60vh
|            "Sua melhor versão começa aqui"              |
+---------------------------------------------------------+
|  H1: Academia Corpo & Força                             |
|  parágrafo de apresentação + botão "Aula grátis"        |
|  [imagem] [imagem] [imagem]  (3 pilares)                |
+---------------------------------------------------------+
|  #modalidades                                           |
|  H2: Nossas modalidades                                 |
|  [card][card][card]  -> col-12 col-md-6 col-lg-4        |
|  [card][card][card]                                     |
+---------------------------------------------------------+
|  FAIXA DE DESTAQUE (fundo laranja) "Primeira aula grátis"|
+---------------------------------------------------------+
|  H2: Dúvidas frequentes   (accordion, 4 itens)          |
+---------------------------------------------------------+
|  RODAPÉ: endereço | menu | créditos                     |
+---------------------------------------------------------+

### 1.4 Identidade visual

| Cor                    | Hex       | Uso                                    |
|------------------------|-----------|----------------------------------------|
| Laranja Corpo & Força  | #E4572E   | destaque, botões, títulos de seção     |
| Grafite                | #1F2328   | fundo escuro, navbar e rodapé          |
| Ciano claro            | #3EC1D3   | detalhes, hover, links                 |

Contraste: branco sobre grafite ≈ 14,5:1; laranja sobre branco ≈ 3,9:1 (só em
elementos grandes/bold); texto corrido #212529 sobre branco ≈ 15:1.

Fontes: Montserrat (títulos, 600/800) e Open Sans (corpo, 400/600), via Google Fonts.

## 2. Método do formulário: POST

1. Os dados são sensíveis e volumosos (nome, e-mail, telefone, idade, observações
   de saúde) e apareceriam na URL e no histórico se fossem por GET.
2. POST é o método para criar um recurso no back-end — cadastrar o interessado
   como lead/aluno — e não tem limite prático para o campo textarea.

O action="processa-contato.php" é exemplo; troque pelo endpoint real na integração.

## 3. Estrutura de pastas

projeto-academia/
|-- index.html
|-- sobre.html
|-- contato.html
|-- leia-me.md
|-- css/estilo.css
|-- img/  (logo.svg, hero-1..3.svg, modalidade-*.svg, equipe-*.svg)
|-- midia/ (video-treino.mp4, trilha-treino.mp3)

Nomes em minúsculas, sem espaços e sem acentos.

## 4. Direitos autorais

Imagens são SVG vetoriais criados para o projeto (uso livre); vídeo e áudio seriam
arquivos do próprio cliente. Se trocar por fotos de banco, usar Pexels ou Unsplash
e manter o crédito no rodapé — já previsto em todas as páginas.

## 5. Testes

- W3C: as três páginas sem erros de estrutura.
- Modo dispositivo (F12) em 375 px, 768 px e 1366 px.
- Foco visível em links, botões e campos na navegação por teclado.
