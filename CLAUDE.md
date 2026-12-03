# Notas Mapão

Mostra a nota e as faltas de cada aluno a partir da planilha do mapão (`.xlsx`), com abas por bimestre, gráficos de evolução e um cartão em imagem para o responsável. Publicado em `https://notas-mapao.onrender.com` e em `/mapao/` do domínio principal.

## Arquivos
- `index.html`: o app inteiro (CSS, HTML e JavaScript). Há um `<script>` enorme com a biblioteca SheetJS embutida (linhas muito longas). **Não edite, não reformate e não leia esse trecho inteiro**: ele fica entre `<script>` e o segundo `<script>`. A lógica do app está no segundo `<script>`.
- Sem build e sem dependências.
- Contador de visitas: GoatCounter (`notasmapao.goatcounter.com`), script no fim do arquivo.

## Como o app lê a planilha (`parse()`)
- Procura a linha com a célula `ALUNO` e lê o cabeçalho em dois níveis: nome da disciplina (célula mesclada) e, embaixo, os rótulos `M` (nota/menção), `F` (faltas) e `AC` (ausência compensada). As colunas são descobertas pelos rótulos, nunca por posição fixa. Uma versão antiga errava por uma coluna por isso.
- Bloco `TOTAL` com `TF`, `Fre(%)`, `FT An`, `Fre An(%)`. Linhas "Aulas Dadas: N" dão o total de aulas por disciplina. A legenda no fim da planilha explica menções não numéricas (ES, EP, ET).
- Nomes de disciplinas vêm sem acento: o app restaura acentos com um dicionário (`ACENTOS`) e capitalização (`bonito()`).
- O bimestre vem de "Tipo Fechamento" (`periodoInfo()`). Vários arquivos da mesma turma viram abas; planilhas de turmas diferentes viram um seletor de turma.

## Recursos
- Evolução por bimestre: gráficos em SVG gerados à mão (`linhas()` e `barras()`), sem biblioteca.
- Cartão do aluno ("Cartão para foto"): imagem PNG desenhada em `<canvas>` (`desenharCartao()`), com salvar e compartilhar. Mostra só o aluno em foco, **sem média da turma e sem nomes de outros alunos**.
- Relatório da turma (botão "Relatório da turma" na lateral, `renderTurma()`): alunos com pontos de atenção, desempenho por disciplina, mais faltas e evolução da turma. A regra de "ponto de atenção" fica em `atencao()` e é a mesma do boletim.
- Impressão: cabeçalho `.phead` (só no papel), A4 com cores. "Imprimir todos os boletins" monta um boletim por página em `#printall` (`imprimirTodos()`), reaproveitando `corpo()`.
- "Exportar planilha" (`exportar()` → `planilhaResumo()` → `montarXlsx()`): .xlsx formatado com as abas Resumo, Notas, Faltas e Disciplinas. Cada aba tem cabeçalho com turma, escola, bimestre e data, cores nas notas e frequências, painel congelado, filtro e impressão em paisagem. **Não usa a SheetJS para gravar** (a versão gratuita não grava formatação): o XML do Office e o zip são montados à mão no padrão mais básico (textos compartilhados, sem fórmulas, zip sem compressão) para abrir em qualquer leitor. Testado no Excel (abre sem reparo e converte para .xls), openpyxl e SheetJS.
- Nota mínima configurável na lateral (padrão 5). Frequência mínima fixa em 75%.

## Cuidados
- Tudo é lido no navegador: nada da planilha é enviado a servidor. Mantenha assim.
- Para testar, gere planilhas inventadas com a mesma estrutura (openpyxl) ou use a planilha que o Alexandre anexar na conversa. Nunca a salve no repositório.

## Idioma e público
- Tudo em português do Brasil (interface, textos, commits e respostas).
- Público: professores da rede estadual de SP (usam no computador e no celular, em redes de escola). Mantenha a interface simples e legível.

## Identidade visual "diário de classe" (padrão novo das Ferramentas do Professor, começou pelo Notas Mapão)
- Ideia: parecer material de escola (caderneta, ficha, diário), não um app genérico. Folhas brancas sobre fundo cinza-claro, linhas de pauta e notas escritas em "tinta".
- Cores (variáveis no `:root`): fundo `#f4f6f8`, folha `#fff`, tinta (texto) `#172033`, grafite (texto secundário) `#4f5b6c`, bordas `#d5dce5`, pauta (linhas de tabela e lista) `#dfe6ef`.
- Verde-lousa para ações e seleção: botão principal `#1f5c45` (hover `#174634`), fundo suave `#e7f0eb`, foco `rgba(31,92,69,.28)`.
- Notas e frequências em tinta: azul-caneta `#1f4fbf` = tudo certo ("nota azul"), ocre `#b45309` = perto do limite, vermelho-caneta `#c81e3a` = abaixo da mínima. Não use verde para "ok": verde é a cor das ações.
- Fontes (Google Fonts): Source Serif 4 (600/700) em títulos, nome do aluno e números grandes (notas, médias, frequências); Public Sans (400/600/700) no resto. Evite Atkinson Hyperlegible: o zero dela é cortado e parece "Ø" nas notas e faltas.
- Formas: cantos de 6 px (8 px na área de soltar arquivo e no modal), bordas de 1 px, sem sombras (só no aviso flutuante), sem degradês e sem manchas desfocadas. Tabelas com cabeçalho sublinhado em tinta e colunas separadas por linhas finas, como a grade do diário. Abas como abas de fichário (aba ativa branca com filete verde no topo). Avisos com faixa colorida à esquerda, não caixas coloridas.
- Evite os vícios de "cara de IA": rótulos em CAIXA ALTA, degradê roxo, tudo em pílula, cartões iguais com sombra.
- Ícones SVG no estilo Lucide. Só tema claro (sem modo escuro).
- Barra de topo com o logo do site e o botão "Ferramentas do Professor" que volta para `https://www.ferramentasdoprofessor.com.br/`.
- Rodapé: "Desenvolvido por Prof. Alexandre Santos" + link "Contato" para `https://www.ferramentasdoprofessor.com.br/contato/`. Não escreva "Especialista" no nome.
- Cores semânticas das etiquetas: âmbar = notas e faltas, azul-céu = AVA/fechamento, roxo = orientação, esmeralda = estágio.

## Privacidade
- Planilhas e relatórios têm dados de alunos (menores). Nunca coloque dados reais de alunos no repositório, em exemplos, testes ou capturas de tela. Use dados inventados.
- Nunca grave telefone, e-mail ou chaves de API em arquivos do repositório (os repositórios, exceto o vagas-ciee, são públicos).

## Fluxo de trabalho com Git
- Faça as mudanças numa branch `claude/<assunto>` a partir da `main` atualizada (`git fetch origin main`).
- Mudanças de visual, lógica ou novas funções: envie a branch e peça aprovação ao Alexandre antes do merge na `main`.
- Ajustes de texto pedidos de forma explícita podem ir direto para a `main`.
- O merge é um avanço direto (fast-forward): `git push origin <branch>:main`. Só faça se `main` for ancestral da branch.
- A `main` publica sozinha no Render. Não crie pull request se não for pedido.
- Não faça commit de `package-lock.json`, `node_modules/` nem `dist/`.
- Mensagens de commit em português, no imperativo, com o corpo explicando o porquê.
- O aviso do hook sobre "commit sem branch remota" pode aparecer atrasado: confirme com `git ls-remote --heads origin <branch>` antes de reenviar.

## Como testar
- Use o Playwright (já instalado: `require('playwright')`) e confira sempre em 1280 px e em 390 px de largura. Verifique que não há rolagem horizontal (`scrollWidth <= innerWidth`) e que não há erros de página.
- A rede da sessão bloqueia vários endereços (CDNs, Google Fonts, GoatCounter, onrender.com). Isso não é defeito do código: as fontes caem para a fonte do sistema e o contador não carrega nos testes locais.
- Capturas de tela com `fullPage` mostram a barra fixa no meio da página: é efeito da captura, não bug.
