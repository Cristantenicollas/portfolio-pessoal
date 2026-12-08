# Relatório técnico - Portfólio Pessoal

**Projeto:** Portfólio Pessoal Web
**Estudante:** Nícollas Cristante Gonçalves
**Curso:** Desenvolvimento de Sistemas
**Unidade curricular:** LIMA / CSS - Estilização e Interfaces Web

## Objetivo e público

O objetivo foi criar uma vitrine simples para apresentar meus projetos, habilidades
e alguns gostos pessoais. O público são colegas, professores e possíveis
recrutadores que queiram conhecer meu trabalho.

## Tecnologias

HTML5 para a estrutura e CSS3 para a estilização. Usei um pouco de JavaScript
apenas no botão de impressão (`window.print()`).

## Onde cada recurso foi usado

| Recurso | Onde está no projeto |
|---|---|
| Seletores de elemento | `body`, `p`, `a`, `img`, `section` no CSS |
| Classes | `.container`, `.botao`, `.card`, `.caixa` |
| IDs | `#topo`, `#menu`, `#inicio`, `#rodape` |
| Seletores agrupados | `h1, h2, h3` e `.card, .caixa` |
| Seletores avançados | `#menu ul li a`, `section > .container`, `a[target="_blank"]`, `.card:first-child` |
| Hexadecimal | `color: #d7e3f4;` no `body` |
| RGB | `color: rgb(94, 184, 255);` nos links |
| RGBA | sombra da foto: `rgba(0, 0, 0, 0.5)` |
| currentColor | borda do botão e da seta |
| Gradientes | `#inicio`, `.botao` e `#rodape` (3 aplicações de `linear-gradient`) |
| Múltiplos backgrounds | `#inicio` usa brilhos, grade tecnológica e a imagem `fundo.svg` (circuitos) em camadas |
| CSS Columns | `.texto-colunas` na seção Sobre mim (`column-count` e `column-gap`) |
| Transformações | `rotate` na foto e na seta, `translate` e `scale` no hover dos cards |
| Transition | menu, botões, cards e itens de habilidades |
| Animation | `aparecer` no título, `balancar` e `brilharFoto` na foto, `gradeAndar` na grade do banner e `varrerLuz` na faixa de luz |
| Border Image | `.card-destaque` (card da Lista de Tarefas) |
| @font-face | início do CSS, usando fontes locais do sistema |
| @page e @media print | final do CSS, com botão de impressão no HTML |

## Links usados

- GitHub: https://github.com/Cristantenicollas
- LinkedIn: https://www.linkedin.com/ (colocar o perfil definitivo)
- E-mail: nicollas.goncalves@edu.senai.br

## Projetos apresentados (retirados do GitHub)

- TechZone: https://github.com/Cristantenicollas/techzone
- API de Produtos: https://github.com/Cristantenicollas/api-produtos-naorelacional
- Cadastro de Alunos: https://github.com/Cristantenicollas/MongoDB
- Demonstração do Cadastro de Alunos: https://mongodb-pkb0.onrender.com

Os projetos mostrados são trabalhos acadêmicos/demonstrativos.

## Justificativa das escolhas visuais

Escolhi um tema escuro com verde e azul neon porque ele combina com a área de
tecnologia e deixa o site com cara de "programação". O fundo tem circuitos,
uma grade fina e brilhos ciano que lembram uma placa de computador. O verde
aparece nos títulos e destaques, e o azul nos links e no rodapé. O layout
começa com uma apresentação grande, depois vão os dados mais importantes
(projetos e habilidades) e no fim ficam os links e o contato.
O banner tem uma grade que sobe sozinha e uma faixa de luz que passa, para
dar a sensação de movimento da tecnologia. A foto tem um brilho pulsante e
os botões ganham um reflexo quando o mouse passa.
O menu fica no topo para facilitar a navegação entre as seções. Em telas
pequenas as colunas viram uma só e os cards se organizam automaticamente.

## Reflexão

1. O recurso mais útil foi o `@media` para responsividade, porque o mesmo site
   funciona no celular e no computador sem precisar de duas versões.
2. A maior dificuldade foi entender o `border-image`, porque ele exige uma
   borda transparente antes de aplicar a imagem. Resolvi testando no navegador.
3. O CSS deu identidade ao site: cores, espaçamento e hierarquia dos títulos
   ajudam o visitante a encontrar o que procura.
4. O portfólio deixa meus projetos e habilidades em um único lugar, fácil de
   compartilhar com quem não me conhece.
