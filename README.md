# 🥋 Card do Batizado de Capoeira

Meu primeiro site autoral, criado para celebrar meu batizado de capoeira, realizado em **12 de dezembro de 2026**.

🔗 **Veja no ar:** https://xgabux.github.io/card-capoeira/

> "Evento lindo, cheio de gente para nos prestigiar."

## O que o site faz

- **Botão "Celebrar 🎉"** — alterna o card entre o tema claro e um tema escuro de celebração (verde e amarelo)
- **Botão "Ver fotos 📸"** — abre e fecha uma mini galeria com 4 fotos do dia do batizado
- **Lightbox** — ao clicar em uma foto da galeria, ela abre ampliada sobre um fundo escuro; clicar de novo fecha

## Tecnologias

- HTML5
- CSS3 (Grid, Flexbox, transições, unidades `vw`/`vh`)
- JavaScript (`addEventListener`, `classList.toggle`, `querySelectorAll` + `forEach`)

## O que aprendi fazendo este projeto

- Separar responsabilidades: o JavaScript alterna classes, e o CSS cuida de toda a aparência de cada estado
- HTML fica fora da tag `<script>` — colar uma `<div>` dentro dela gera `SyntaxError: Unexpected token '<'` e para o script inteiro
- Extensões de arquivo duplicadas (`.jpeg.jpeg`) quebram o caminho das imagens — e o Windows pode escondê-las se a opção "Extensões de nomes de arquivos" estiver desligada
- Publicar um site de verdade com Git, GitHub e GitHub Pages

## Sobre mim

Sou Gabriel Medeiros, estudante de Ciência de Dados (EAD) em Brasília, construindo meu portfólio prático com projetos pequenos e autorais como este.