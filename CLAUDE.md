# cais — site institucional

Site one-page estático da **cais**, produtora audiovisual em Volta Redonda / RJ.
O nome é sempre `cais`, em caixa baixa, sem "estúdio". Autoridade criativa: **Ferreira** (Hudson Ferreira, fundador).

No ar em https://www.cais.tv.br, pela Vercel (time `cais17`, projeto `cais-site`). O que entra na `main` vai para o ar sozinho.

## Stack
- HTML + CSS + JavaScript puro (vanilla). **Sem framework, sem build, sem dependências.**
- É um único `index.html` com o CSS no `<head>` e um `<script>` no fim do `<body>`.
- Para ver localmente: `python3 -m http.server` e abrir http://localhost:8000. Abrir o arquivo direto
  no navegador também funciona, mas o mar da abertura fica parado.
- `.vercelignore` tira do ar os arquivos de uso interno.

## Identidade (dez/2026)
A fonte única é o sistema de design da cais: https://claude.ai/artifact/4gq2BhSC3L8ETKyE2BwWeZ
- Cores: verde noite `#021D18`, verde profundo `#003A32`, creme `#ECE4D2`. Ouro `#FFAD00` e mar `#005CEB`
  só no contorno de foco. Tokens no `:root` do CSS. O creme é o branco da marca: não usar `#FFFFFF`.
- Tipografia: **GC Cultivo** nas frases (Light, com Bold no que pesa) e **GC Fentura** em todo o resto.
  O arquivo original da GC Cultivo não desenha o til: os `.woff2` daqui já têm o til corrigido.
- A ideia: a foto manda e a frase entra na cena. Letra grande de margem a margem e texto miúdo sublinhado.
- Cantos retos, sem degradê sobre foto, sem símbolo de enfeite.
- Fotos com o mesmo tratamento (`filme` nas escuras, `duas tintas` nas claras). Foto real, própria ou de banco.
  Marca e texto de terceiros são apagados.
- Textos sem travessão, exclamação ou emoji.
- Produto = **somente produção audiovisual**. NÃO mencionar campanhas pontuais nem identidade
  visual/design como serviço.

## Seções (ordem)
Abertura (o símbolo se abre, a frase passa atrás do homem, o mar se move) → Sobre e serviços →
Trabalhos → Reel → A travessia → Direção, não apenas execução → Direção criativa → Contato → Rodapé.

**A sanfona dos trabalhos não muda.** Mesmos filmes, mesma ordem, mesmo ciclo de 2,4 s e mesma animação do
site anterior (decisão do Hudson em 23/12/2026). Só a letra e as cores mudaram.

## Estrutura
```
index.html              # página inteira (HTML + CSS + JS)
assets/fonts/           # GCCultivo-*.woff2 e GCFentura-*.woff2
assets/img/abertura*    # foto da abertura, recorte do homem (-frente) e máscara do mar (-mar); -cel é o celular
assets/img/set*         # cena "direção, não apenas execução."
assets/img/case-1..7    # capas da sanfona
assets/img/hudson.webp  # retrato recortado
assets/img/grao-*.png   # grão das fotos
assets/img/compartilhar.jpg  # imagem que aparece quando alguém manda o link
assets/img/favicon.*    # ícone da aba
assets/video/cais_30s_web.mp4  # reel sem som
```
Sobraram da identidade anterior e a página não usa mais: `Gcgatuzo*`, `Grityle_Black.otf`, `Grytle.woff`,
`logo_site.png`, `logo_rodape.png`, `hudson-ferreira.jpg` e `cais_30s.mov`.

## Ao mexer
- Cada linha grande tem `--k` (corpo em % da largura) e `--e` (recuo da primeira letra), medidos para aquele
  texto. Mudou a frase, meça de novo, senão ela corta ou não chega à margem.
- As linhas grandes existem duas vezes, computador (`.d`) e celular (`.c`), com `aria-hidden`. O texto que o
  Google e o leitor de tela leem está no `.sr` ao lado: mude os três juntos.
- Nas cenas, a posição da frase vem de `--x`, `--y` e `--t`, na escala de 1440 (computador) ou 1080 (celular).

## Contato
WhatsApp `5524999813004` (rodapé, botão e script do formulário), e-mail `caisestd@gmail.com`, Instagram `@cais.tv`.

## Acessibilidade / comportamento
- O ciclo automático dos painéis de Trabalhos roda em qualquer tela (inclusive toque); o hover assume no desktop.
- O filme e o reel tocam dentro da página, um de cada vez. Esc fecha.
- Nada fica invisível se o IntersectionObserver não disparar, e a página se lê sem JavaScript.
- `prefers-reduced-motion` para o mar, o grão, a abertura e o reel; o ciclo de Trabalhos é navegação e segue ativo.
