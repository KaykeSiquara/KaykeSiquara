<p align="center">
  <img src="assets/header.pt-BR.svg" width="100%" alt="Kayke Siquara Mendonça. Designer UI/UX e desenvolvedor front-end que entrega o que desenha, com acessibilidade verificada por script, não a olho. Rio de Janeiro, Brasil: remoto, híbrido ou presencial, disponível para mudança.">
</p>

<p align="center">
  <a href="https://kayke-siquara.vercel.app/"><img src="assets/btn-portfolio.pt-BR.svg" height="44" alt="Portfólio"></a>
  <a href="https://www.linkedin.com/in/kaykesiquaramendonca"><img src="assets/btn-linkedin.svg" height="44" alt="LinkedIn"></a>
  <a href="mailto:kayke.siquara99@gmail.com"><img src="assets/btn-email.pt-BR.svg" height="44" alt="E-mail"></a>
</p>

<p align="center">
  <a href="https://github.com/KaykeSiquara"><b>Read in English</b></a>
</p>

## Sobre

Designer UI/UX e desenvolvedor front-end, o perfil híbrido que muitas vezes se chama UX engineer ou design engineer. Eu entrego o que desenho: a tela no Figma e o componente em React e TypeScript.

Meu melhor trabalho é em interfaces densas e cheias de dados, como tabelas financeiras, conciliação, formulários longos e dashboards, e no que sustenta essas interfaces: design systems, TypeScript estrito e acessibilidade WCAG 2.1 AA verificada por script, não a olho.

Nos últimos meses tenho construído produtos em volta de modelos de linguagem: um agente que as pessoas supervisionam, um design system para texto em streaming e aprovações, e um assistente visual para quem usa leitor de tela. Os três estão abaixo, com demonstrações que rodam sem chave de API.

Trabalho em inglês e português: inglês fluente, depois de um ano morando e estudando na Nova Zelândia, e português nativo.

## Instituto INATOS · 2024 – 2026

Uma organização sem fins lucrativos com oito programas sociais para famílias em situação de vulnerabilidade. Fui responsável pelo design e pelo front-end do sistema interno de gestão e levei o sistema de um protótipo em Streamlit até a produção, no lugar de uma teia de planilhas. Ele foi entregue em 2026 e continua em uso.

<p align="center">
  <img src="assets/impact.pt-BR.svg" width="100%" alt="O Instituto INATOS em números: 117 telas, 15 módulos com 5 perfis de acesso, 31 pessoas em 4 departamentos usando todo dia e 43% mais documentos no mesmo tempo. CSS de 151 KB para 69 KB, 4.292 cores fixas no código trocadas por cerca de 40 utilitários de token, 55 componentes duplicados reduzidos a 13 primitivos e erros de TypeScript de 30 para 0.">
</p>

- **O critério de sucesso veio antes da primeira tela.** O número na tela é o número que vai para o relatório, e quem lê consegue rastrear de onde ele veio. O relatório financeiro não atrasa mais.
- **Um design system do zero.** Uma paleta em OKLCH derivada das quatro cores da marca, um papel semântico por matiz, tema claro e escuro, e um contrato de sete estados para cada controle.
- **Uma hierarquia de ações que se sustenta.** 49 botões estavam em cerca de 2,4:1 de contraste, e toda ação herdava a cor do contexto. 79 passaram a primário, e só os 8 que apagam dados ficaram como perigo.
- **Densidade sem rolagem horizontal.** Cinco faixas de tela, de 360 a 1920 px, com container queries: as tabelas viram cartões abaixo de 675 px, e a coluna de ID fica fixa no tablet.
- **Acessibilidade, contada.** Uma auditoria dos 15 módulos rastreou 247 achados até a causa. Nomes acessíveis em 257 de 257 campos e 80 de 80 botões só com ícone, foco preso e devolvido em 56 diálogos, antes 0, e `aria-sort` em 37 colunas.
- **Sem etapa no servidor.** Renomeação de arquivos em lote com a File System Access API, OCR de PDF no navegador com revisão antes de salvar, exportação em XLSX e leitura de DOCX.
- **Validado em campo.** Os quatro departamentos, observados no uso real durante todo o desenvolvimento, com os pedidos transformados num backlog priorizado e entregue em sprints de Scrum.

Um relato mudou a paleta. Uma usuária não conseguia distinguir um valor laranja de um vermelho num número de 14 px, embora os dois passassem no contraste. Medir a distância perceptual em OKLab encontrou o problema, e abrir 36° entre as matizes resolveu.

<p align="center">
  <img src="assets/distance.pt-BR.svg" width="100%" alt="Dois valores, um laranja e um vermelho, que passavam no contraste mas pareciam iguais. Levar o laranja para a matiz 56° e o vermelho para 20° abriu 36° entre eles: 62% mais distintos no tema claro e 80% no escuro.">
</p>

## Código aberto

Cinco repositórios, todos MIT. O BuyPilot e o Lumos rodam os modelos no próprio navegador, então as demonstrações abrem sem cadastro e sem chave de API. Todos estão em português e inglês, com tema claro e escuro e um layout próprio para o celular e outro para o computador.

<table>
  <tr>
    <td width="33%" valign="top"><a href="https://buypilot-app.vercel.app/demo"><img src="assets/s-buypilot.pt-BR.png" width="100%" alt="A página inicial do BuyPilot: agente de compras para pequenas empresas, ao lado do resultado da demonstração: dividir a compra entre dois fornecedores por R$ 7.000,80, com um CNPJ inválido apontado e uma mensagem aguardando aprovação"></a><br><b><a href="https://github.com/KaykeSiquara/buypilot">BuyPilot</a></b><br><sub>Agente de compras · 55 testes</sub></td>
    <td width="33%" valign="top"><a href="https://siquara-system.vercel.app"><img src="assets/s-system.pt-BR.png" width="100%" alt="A página do ApprovalCard na documentação do S-System: um agente pede para enviar uma contraproposta, com o preço antigo riscado, o novo e os botões Aprovar e Recusar"></a><br><b><a href="https://github.com/KaykeSiquara/s-system">S-System</a></b><br><sub>Design system para IA · 233 testes</sub></td>
    <td width="33%" valign="top"><a href="https://siquara-lumos.vercel.app"><img src="assets/lumos.pt-BR.png" width="100%" alt="O Lumos no computador: uma conta de luz escolhida entre as fotos de exemplo e a leitura dela, com certeza média e o motivo"></a><br><b><a href="https://github.com/KaykeSiquara/lumos">Lumos</a></b><br><sub>Assistente visual · 33 testes</sub></td>
  </tr>
</table>

**[BuyPilot](https://github.com/KaykeSiquara/buypilot).** Um agente de compras para pequenas empresas. Ele lê orçamentos colados de e-mail, WhatsApp ou PDF, extrai itens, preços e condições com um modelo pequeno que roda no navegador, conferido linha a linha contra o orçamento, converte tudo para a unidade do pedido, aponta riscos como CNPJ inválido, item faltando ou orçamento vencido e rascunha a resposta ao fornecedor. O plano, cada chamada de ferramenta e cada decisão ficam na tela, todo valor leva ao trecho de onde saiu, e nada é enviado sem a aprovação de uma pessoa. Um conjunto de 83 orçamentos gerados, com gabarito, roda como eval no CI. [Demonstração](https://buypilot-app.vercel.app/demo).

**[S-System](https://github.com/KaykeSiquara/s-system).** Um design system em React para interfaces em que um modelo escreve, decide ou age. Além de oito componentes base, tem seis de IA: texto em streaming, certeza, citação, chamada de ferramenta, plano do agente e aprovação, cada um conferido contra um contrato de oito estados, do ocioso ao cancelado. O texto em streaming chega ao leitor de tela uma frase por vez, e um teste conta os anúncios. Vem com um servidor MCP e um lint para agentes de código, e um plugin de Figma que roda o contrast-gate nas Variables. [Documentação](https://siquara-system.vercel.app).

**[Lumos](https://github.com/KaykeSiquara/lumos).** Um assistente visual para pessoas cegas ou com baixa visão. Você escolhe uma foto e ele descreve a cena, lê o texto e responde perguntas, por texto ou por voz. Foi desenhado primeiro para leitor de tela: o foco vai para o próximo passo, a resposta é anunciada por frase e termina dizendo o quanto o modelo tem certeza, com uma palavra e marcas preenchidas, não só com cor. O texto é lido no próprio celular com Tesseract.js e a cena é descrita por um modelo de visão pequeno no navegador, então a foto não sai do aparelho. [Demonstração](https://siquara-lumos.vercel.app).

**[contrast-gate](https://github.com/KaykeSiquara/contrast-gate).** Uma trava de contraste WCAG 2.1 para design tokens, sem dependências, que separa legibilidade, que é contraste, de distinção, que é distância em OKLab. 37 testes. A linha que falha abaixo é real: veio do meu próprio portfólio.

<p align="center">
  <img src="assets/gate.pt-BR.svg" width="100%" alt="O contrast-gate rodando no npm run build: dois pares do tema escuro passam, o placeholder do tema claro falha com 2,03:1 contra um mínimo de 4,5, e o build para com código de saída 1 antes do vite build.">
</p>

**[react-keyboard-primitives](https://github.com/KaykeSiquara/react-keyboard-primitives).** Um combobox e um diálogo headless para React, sem dependências, em que o comportamento de teclado é o produto. O combobox aponta as opções com `aria-activedescendant` em vez de mover o foco, e o focus trap do diálogo é escrito à mão. 29 testes.

<p align="center">
  <img src="assets/keyboard.pt-BR.svg" width="100%" alt="Um combobox de período contábil. As setas movem a opção ativa pelos meses e o Enter escolhe fevereiro, enquanto o anel de foco nunca sai do campo e expect(input).toHaveFocus() passa.">
</p>

## Ferramentas

<p align="center">
  <img src="assets/stack.pt-BR.svg" width="100%" alt="Design: Figma, Figma Make, design tokens, OKLCH, WCAG 2.1 AA. Front-end: React 18 e 19, TypeScript, Next.js, Vite 6, Tailwind CSS v4, Radix UI, TanStack Query, Motion, Recharts. IA: Transformers.js, Zod, MCP, evals, Web Speech API. Qualidade: Vitest, Testing Library, Playwright, axe. Entrega: GitHub Actions, Vercel, Docker, Git. Também Python, SQL e PowerShell. A paleta destas imagens, medida sobre a cor do cartão: 14,47:1, 8,59:1, 9,46:1, 7,22:1 e 4,91:1.">
</p>

## Decisões que eu sempre tomo

- **Contraste é teste, não opinião.** Um par que fica abaixo do mínimo derruba o build.
- **Legibilidade e distinção são perguntas diferentes.** Contraste responde a primeira, distância em OKLab a segunda.
- **Cor nunca é o único sinal.** Um status também leva um símbolo e uma palavra.
- **O foco fica onde a pessoa está.** Todo diálogo prende o foco e devolve.
- **Movimento é opcional.** Toda animação desta página para para quem pede movimento reduzido no sistema.

## Formação e certificações

**Análise e Desenvolvimento de Sistemas** · UNISUAM, Rio de Janeiro · 2025 – 2027 (cursando)

- **Google Developer Program:** Learn Accessibility, Learn Performance
- **freeCodeCamp:** JavaScript, Responsive Web Design, Front-End Development Libraries
- **Udemy:** UX & Design Thinking, Pro Figma | UI Design
- **SCRUMstudy:** Scrum Fundamentals Certified

<p align="center">
  <sub>Se algum repositório aqui afirma mais do que mede, abra uma issue nele. Isso é um bug, e eu quero saber.</sub>
</p>
