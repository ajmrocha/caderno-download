# Caderno

O Caderno é um aplicativo de anotações para Windows. Você escreve num editor visual, com o resultado final na tela (sem símbolos de formatação). O texto pode receber destaques, quadros, imagens e anotações. Há temas e papéis de caderno. Uma IA instalada no seu computador pode responder perguntas e traduzir. Tudo fica guardado no seu PC.

![O Caderno com o tema Caderno: página com título, destaques, lista, quadro e anotação](docs/imagens/visao-geral.png)

## Baixar

**[Baixar o instalador (Caderno-instalador.exe)](https://github.com/ajmrocha/caderno-download/releases/latest/download/Caderno-instalador.exe)**

Ou, sem instalar: **[versão portátil (Caderno-portatil.zip)](https://github.com/ajmrocha/caderno-download/releases/latest/download/Caderno-portatil.zip)**, para usar num pendrive (veja [Versão portátil](#versão-portátil-sem-instalar)).

Os links sempre levam à versão mais nova. Todas as versões estão em [Releases](https://github.com/ajmrocha/caderno-download/releases).

Como instalar: veja [Instalar](#instalar) e [Versão portátil](#versão-portátil-sem-instalar), mais abaixo.

## O que o Caderno faz

### Sumário

- [Cadernos e páginas](#cadernos-e-páginas)
- [Escrever e formatar](#escrever-e-formatar)
- [Destaques](#destaques)
- [Quadros e linhas divisórias](#quadros-e-linhas-divisórias)
- [Formas e setas](#formas-e-setas)
- [Tabelas](#tabelas)
- [Imagens](#imagens)
- [Anotações](#anotações)
- [Aparência](#aparência)
- [Página em duas colunas](#página-em-duas-colunas)
- [Tradução](#tradução)
- [Perguntar à IA](#perguntar-à-ia)
- [Arquivos: salvar, abrir e exportar](#arquivos-salvar-abrir-e-exportar)
- [A janela](#a-janela)
- [Atalhos](#atalhos)
- [Privacidade](#privacidade)

### Cadernos e páginas

- **Barra lateral:** a lista de cadernos. Recolhe e volta pelo botão do canto ou com **Ctrl+\\**.
- **Abas de cima:** as páginas do caderno escolhido. O **+** cria uma página; **Novo caderno** cria um caderno com a primeira página.
- **Renomear:** clique duplo no nome (na aba, na barra lateral ou no título da folha).
- **Excluir:** botão direito na aba (página) ou no caderno. O app confirma antes.
- **Nome na folha:** cada página mostra o nome no alto da folha, no centro. Com o botão direito no nome, ele vai para a esquerda ou para a direita, ou some da folha e fica só na aba. O mesmo está no menu de opções e no botão direito na aba.
- **Guardado sozinho:** o texto é guardado no PC enquanto você escreve, sem precisar salvar.

### Escrever e formatar

O editor é visual: o que aparece é o resultado, sem `**` ou `#` na tela.

- **Barrinha da seleção:** ao selecionar um trecho aparece uma barrinha com **B** (negrito), ***I*** (itálico), **A−** e **A+** (letra menor ou maior só no trecho), e os ícones **Destacar**, **Quadro** e **Anotar**. O **⋯** abre o resto das opções.
- **Botão direito:** o mesmo menu em qualquer lugar. Sobre um trecho selecionado, ele começa por **Destacar…**, **Anotar o trecho**, **Perguntar à IA** e **Traduzir…**. Depois vêm **Emoji ou símbolo…**, **Alinhar**, **Desenhar**, **Linha divisória**, **Quadro**, **Tabela…**, **Duas colunas lado a lado**, **Página em duas colunas** e **Esconder o nome da página**.
- **Alinhar:** no botão direito, **Alinhar** põe o parágrafo (ou os parágrafos selecionados) à esquerda, no centro, à direita ou justificado. Clicar de novo no mesmo volta ao normal da página. Atalhos: **Ctrl+Shift+L**, **E**, **R** e **J**.
- **Emojis e símbolos:** **Emoji ou símbolo…** no botão direito, ou **Ctrl + .** no texto. A busca é em português (coração, seta, estrela…), e os usados ficam em **Recentes**. A última aba, **Setas e formas**, tem setas (→ ⇒ ↳), formas (● ■ ◆ ★), marcas (✓ ✗ ☐) e sinais (± ≠ ½). Elas entram como letras, na cor do texto. **Shift + clique** põe vários sem fechar.
- **Vários trechos de uma vez:** com o **Ctrl** apertado, arraste (ou dê um clique duplo numa palavra) para selecionar mais um trecho sem perder os anteriores. Destacar, negrito, itálico, sublinhado, tamanho da letra e alinhamento valem para todos de uma vez, e um **Ctrl+Z** desfaz tudo. **Ctrl+C** copia o texto de todos, um por linha. Anotar, traduzir, perguntar à IA e quadro pedem um trecho só. Digitar, apagar, **Esc** ou clicar sem o Ctrl voltam a um trecho só.
- **Atalhos de digitação:** no começo da linha, `# `, `## ` e `### ` viram títulos; `- ` vira lista; `1. ` vira lista numerada; `> ` vira citação; ` ``` ` vira bloco de código; `---` vira linha divisória.
- **Pauta alinhada:** todo bloco (título, lista, citação, código, quadro, imagem) ocupa um número inteiro de linhas, então o texto nunca sai das linhas do papel. Um trecho com letra maior também não muda a altura da linha.

![Menu do botão direito sobre um trecho selecionado](docs/imagens/menu.png)

![Seletor de emojis e símbolos aberto no texto (Ctrl + .)](docs/imagens/emojis.png)

### Destaques

São 19 tipos, cada um em várias cores, e podem ser combinados (por exemplo, marca-texto + sublinhado + cor da letra):

| Grupo | Tipos |
| --- | --- |
| Fundo | Marca-texto, Giz (normal, vertical, diagonal, cruzado), Hachura, Pontilhado, Meia-marca |
| Contorno | Contorno, Círculo, Rabisco retangular, Rabisco oval |
| Linha | Sublinhado, Ondulado, Sublinhado pontilhado |
| Letra | Cor da letra, Neon, Terminal, Fonte |

- **Paleta:** pelo ícone **Destacar** da barrinha ou por **Destacar…** no botão direito. Cada linha tem um **×** para tirar aquele tipo, e no fim fica **Remover todos os destaques do trecho**.
- **Recentes:** os últimos destaques usados ficam no alto da paleta.

![Paleta de destaques](docs/imagens/destaques.png)

### Quadros e linhas divisórias

- **Quadro:** uma borda em volta de um ou mais parágrafos (pela barrinha ou pelo botão direito). Escolha a espessura, a forma (reta, traço, pontos), os cantos, a cor e um efeito neon.
- **Linha divisória:** pelo botão direito ou digitando `---`. Tem as mesmas opções de espessura, forma, cor e neon.
- Os dois avançam um pouco sobre a margem, sem empurrar o texto.

### Formas e setas

- **Desenhar:** no botão direito, a linha **Desenhar** tem retângulo, elipse, linha, seta e seta dupla. Escolha uma e arraste sobre a folha. Com **Shift**, a linha sai reta (a cada 45°) e o retângulo e a elipse saem com os lados iguais. **Esc** cancela.
- **Presa ao texto:** a forma fica presa ao parágrafo onde foi desenhada. Se o texto mudar de lugar (linha nova acima, letra maior, outro tema, janela mais larga, página em duas colunas), ela vai junto. Juntar linhas com Backspace ou Delete não apaga a forma.
- **Mexer:** clique no traço para selecionar. Arraste o traço para mover, ou as bolinhas das pontas e dos cantos para mudar o tamanho. **Delete** apaga a forma selecionada, e **Ctrl+Z** desfaz.
- **Estilo:** botão direito na forma. Dá para trocar a forma (de linha para seta, por exemplo), a espessura, o traço (reto, traço, pontos), a cor, o neon e, no retângulo e na elipse, um fundo leve.
- **Ainda não tem:** texto dentro da forma, girar e desenho livre. As formas saem no PDF; no Word e no Markdown, ficam de fora.

![Retângulo, elipse e setas desenhados sobre a página](docs/imagens/formas.png)

### Tabelas

- **Inserir:** botão direito → **Tabela…**. Passe o mouse na grade para escolher quantas colunas e linhas e clique. A primeira linha vem como título, em negrito.
- **Escrever:** **Tab** vai para a célula seguinte (na última, cria uma linha nova) e **Shift+Tab** volta.
- **Linhas e colunas:** botão direito dentro da tabela. **Linha**: acima, abaixo ou apagar; **Coluna**: à esquerda, à direita ou apagar; **Linha de título** liga e desliga; **Apagar a tabela**.
- **Mesclar:** arraste de uma célula para outra para selecionar várias e use **Mesclar as células** no botão direito. **Dividir a célula** separa de novo.
- **Na pauta:** cada linha da tabela ocupa linhas inteiras do papel. No pautado e no quadriculado, as linhas do papel separam as linhas da tabela, com faixas alternadas; no liso e no pontilhado, a tabela tem a grade completa.
- **Ainda não tem:** arrastar a largura das colunas (elas dividem a largura por igual). Na tradução da página, a tabela fica como está, sem ser traduzida.
- **Arquivos:** a tabela sai no PDF, no Word e no Markdown, e tabelas de arquivos do Word e do Markdown abertos no Caderno chegam como tabelas.

### Imagens

- **Colar ou arrastar:** **Ctrl+V** com uma imagem copiada, ou arraste o arquivo para a página (PNG, JPG, GIF, WebP, BMP).
- **Tamanho:** arraste as bordas da imagem.
- **Botão direito:** alinhar à esquerda, no centro ou à direita; **Copiar imagem**; **Salvar como PNG**; **Tamanho original**; **Apagar**.
- As imagens ficam guardadas no PC, junto do caderno.

### Anotações

- **Criar:** selecione um trecho e use **Anotar** (barrinha ou botão direito). Escreva a nota; o trecho ganha um sublinhado pontilhado e um pequeno ícone.
- **Ler:** clique no ícone para abrir a nota num balão.
- **Imagens na nota:** cole com Ctrl+V ou use o botão de imagem do balão.
- **Pela IA:** uma resposta sobre um trecho pode virar anotação nesse trecho (veja [Perguntar à IA](#perguntar-à-ia)).

### Aparência

Tudo pelo menu de opções (o botão de controles no canto de cima).

- **Temas:** 42 temas, de claros e escuros simples até papéis de caderno, pergaminho, terminais retrô, paletas de programador, uma cidade futurista (Neon 2099), um muro de grafite (Grafite) e o abrigo do Fallout (Abrigo). O tema Automático segue o Windows.
- **Letra própria em cada tema:** cada tema tem a sua letra (no Creme, Lora; no E-ink, Literata; no Drácula, Fira Code…), menos Automático, Claro e Escuro. As letras vão dentro do app e valem em qualquer PC.
- **Qualquer letra em qualquer tema:** no menu de opções, **Letra** escolhe a letra do texto e a do resto do app, só para o tema em uso. O grupo **Letras dos temas** traz a letra de cada tema com o nome dele ao lado, como "Ubuntu (Ubuntu)" e "Inter (macOS)". O título da página continua na letra do tema.
- **Cor do fundo:** em **Cor do fundo**, o tema em uso ganha outro fundo (cores prontas ou qualquer outra). Se o fundo escolhido for escuro num tema claro (ou o contrário), a letra se ajusta sozinha para dar para ler.
- **Monitor antigo:** nos temas CRT, a chave **Tela curva** entorta a imagem como num tubo. Com ela desligada, a tela fica reta e o clique cai exatamente no lugar; com ela ligada, perto das bordas o clique fica um pouco fora do desenho.
- **Papel:** liso, pautado, quadriculado ou pontilhado, com margem opcional.
- **Cor da letra:** escolhida por tema.
- **Tamanho:** **Ctrl +**, **Ctrl −**, **Ctrl 0** ou **Ctrl + roda do mouse** (de 12 a 40 px).
- **Texto justificado:** liga e desliga.
- **Transparência:** a janela pode ficar com vidro fosco, mostrando o que está atrás.
- O menu separa o que vale **só para esta página** (duas colunas, nome na folha, traduzir, exportar) do que vale para **todas as páginas** (papel, margem, justificar, tamanho, transparência).

![Os temas Neon 2099, Grafite e Abrigo, cada um com a sua letra](docs/imagens/temas-novos.png)

![Menu de opções](docs/imagens/opcoes.png)

### Página em duas colunas

Para ler e escrever como num livro, sem rolar a página.

- **Ligar:** botão direito na página → **Página em duas colunas** (ou o menu de opções).
- **Como corre o texto:** ele enche a primeira coluna até o pé da janela e só então continua na segunda.
- **Folhas:** cheias as duas colunas, o texto segue na folha seguinte. Vira-se a folha com **‹ 1 / 2 ›**, com a roda do mouse ou com **PageUp/PageDown**. A folha acompanha o cursor enquanto você escreve.
- **Na janela:** a altura das colunas acompanha o tamanho da janela e da letra. A pauta fica alinhada nas duas colunas.

![Página em duas colunas, folha 1 de 3](docs/imagens/duas-colunas.png)

### Tradução

A tradução usa a IA instalada no PC (veja [Perguntar à IA](#perguntar-à-ia)).

- **Traduzir um trecho:** selecione e use **Traduzir…** (botão direito ou o ⋯ da barrinha). A tradução aparece no painel da IA. De lá ela pode ser inserida na página, virar anotação ou trocar o trecho.
- **Traduzir a página:** botão direito na aba → **Traduzir a página…**. Há dois jeitos:
  - **Lado a lado:** o original à esquerda e a tradução à direita, linha por linha, na mesma página.
  - **Numa página nova:** só a tradução, numa página separada, com o mesmo formato da original.
- **Tradução automática:** nas colunas lado a lado, o que você escreve à esquerda é traduzido à direita depois de uma pausa na digitação. Só as linhas que mudaram vão para a IA. Em cima das colunas aparece o idioma, com um link para **desligar**.
- **Seleção espelhada:** selecionar uma palavra num lado marca a palavra correspondente do outro, mesmo quando a ordem das palavras muda entre os idiomas.
- **Destaques e quadros nos dois lados:** destacar ou pôr um quadro num lado faz o mesmo no trecho correspondente do outro.
- **Voltar ao original:** botão direito nas colunas → **Tirar a tradução (fica só o original)**.

![Tradução lado a lado: "destacar" selecionado à esquerda marca "highlight" à direita](docs/imagens/traducao.png)

### Perguntar à IA

Um painel de conversa ao lado da página (**Ctrl+J** ou o ícone de conversa no alto).

- **Quem responde:** **Claude** (Claude Code), **Gemini** (Antigravity) ou **Codex**, os que estiverem instalados no PC. Cada um usa a conta e a assinatura da própria pessoa; não precisa de chave de API.
- **Contexto:** a pergunta vai junto com a página aberta ou com o trecho selecionado (dá para tirar e fazer uma pergunta geral).
- **Respostas:** podem ser copiadas, inseridas na página ou, se a pergunta foi sobre um trecho, **colocadas como anotação** nele.
- **Fluxos, diagramas e gráficos:** a IA desenha fluxogramas, mapas mentais, linhas do tempo e gráficos, que entram na página como imagem.
- **Imagens:** Gemini e Codex podem gerar ilustrações.
- **Pesquisar na web:** o botão **Web** permite que a IA pesquise na internet quando a pergunta pede algo atual. A resposta traz os links das fontes.
- **Conversas:** continuam de onde pararam. As anteriores ficam guardadas e podem ser reabertas.
- **Sem IA instalada:** o painel mostra um guia com o que cada uma precisa e o comando oficial de instalação.
- **Segurança:** as IAs só respondem. Nenhuma mexe em arquivos ou roda comandos no PC.

![Painel da IA com um resumo da página em tópicos](docs/imagens/ia.png)

### Arquivos: salvar, abrir e exportar

- **Salvar o caderno:** **Ctrl+S** grava o caderno inteiro num arquivo `.caderno` (todas as páginas e imagens num arquivo só, para backup ou para abrir em outro PC). **Ctrl+Shift+S** salva com outro nome.
- **Abrir:** **Ctrl+O** abre um `.caderno`. Também abre outros arquivos como uma página nova:
  - **Word (.docx):** títulos, negrito, itálico, listas, links, imagens e marca-texto.
  - **PDF:** o texto, em parágrafos e títulos (as imagens do PDF não vêm).
  - **Markdown (.md):** com as imagens que estão no PC; `==texto==` vira marca-texto.
  - **Texto (.txt).**
- **Exportar a página:** botão direito na aba (ou o menu de opções) → PDF, Word ou Markdown.
  - **PDF:** como aparece na tela, em fundo branco, com as anotações listadas no fim.
  - **Word:** com títulos, listas, imagens, quadros, destaques em cores e anotações como notas de rodapé.
  - **Markdown:** marca-texto como `==texto==`, anotações como notas `[^1]` e as imagens numa pasta ao lado.

### A janela

- **Fixar por cima:** o botão de alfinete deixa o Caderno por cima dos outros programas.
- **Ocultar do compartilhamento de tela:** o botão de olho esconde a janela de quem está vendo a sua tela (e de gravações). Você continua vendo normalmente.

### Atalhos

| Atalho | O que faz |
| --- | --- |
| Ctrl+S / Ctrl+Shift+S | Salvar o caderno / Salvar como |
| Ctrl+O | Abrir (caderno, Word, PDF, Markdown ou texto) |
| Ctrl+J | Abrir e fechar o painel da IA |
| Ctrl+\\ | Recolher e mostrar a barra lateral |
| Ctrl+B / Ctrl+I / Ctrl+U | Negrito / itálico / sublinhado |
| Ctrl+Shift+> / Ctrl+Shift+< | Letra maior / menor só no trecho selecionado |
| Ctrl+Shift+L / E / R / J | Alinhar o parágrafo à esquerda / no centro / à direita / justificado |
| Ctrl + . | Emojis, setas, formas e sinais |
| Shift (desenhando) / Esc | Forma reta ou de lados iguais / cancelar o desenho |
| Ctrl + arrastar / Ctrl + clique duplo | Selecionar mais um trecho, sem perder os anteriores |
| Tab / Shift+Tab | Célula seguinte / anterior da tabela |
| Ctrl + / Ctrl − / Ctrl 0 | Letra do texto maior / menor / padrão (também Ctrl + roda do mouse) |
| Ctrl+Z / Ctrl+Y | Desfazer / refazer |
| PageUp / PageDown | Virar a folha (página em duas colunas) |
| Enter / Shift+Enter | No chat: enviar / quebrar a linha |

### Privacidade

- **No seu PC:** os cadernos, as páginas e as imagens ficam no seu computador. Não há conta nem nuvem.
- **O que sai do PC:** só o que vai para a IA, e só quando você usa uma função dela: a pergunta e a página ou o trecho escolhido, ou o texto a traduzir. Vai para a IA escolhida, pela conta da própria pessoa. Com a tradução automática ligada, o texto escrito nas colunas vai a cada pausa. Com a pesquisa na web ligada, a IA também pesquisa na internet a partir da pergunta.

## Instalar

1. Baixe o arquivo e dê dois cliques nele.
2. O Windows pode mostrar a mensagem "O Windows protegeu o computador", porque o instalador não tem assinatura digital. Clique em **Mais informações → Executar assim mesmo**.
3. O Caderno é instalado só para o seu usuário, sem pedir senha de administrador, e cria atalhos na área de trabalho e no menu Iniciar.

Para desinstalar: **Configurações do Windows → Aplicativos → Caderno**.

## Versão portátil (sem instalar)

**[Baixar a versão portátil (Caderno-portatil.zip)](https://github.com/ajmrocha/caderno-download/releases/latest/download/Caderno-portatil.zip)**

Para usar num pendrive ou num computador onde você não quer instalar nada:

1. Descompacte o arquivo. Sai uma pasta chamada **Caderno**.
2. Dê dois cliques em **caderno.exe**, dentro dela. O mesmo aviso do Windows pode aparecer na primeira vez.
3. Os cadernos ficam na pasta **dados**, criada dentro da pasta Caderno. Para levar para outro computador, copie a pasta Caderno inteira. Não apague o arquivo `portatil.txt`.

## Requisitos

- Windows 10 ou 11, de 64 bits.
- Cerca de 125 MB para baixar o instalador, ou 161 MB a versão portátil.

## Seus dados

Os cadernos ficam no seu computador: na pasta `%APPDATA%\caderno` com o instalador, ou na pasta `dados` da versão portátil. Não há conta nem nuvem. Desinstalar o app não apaga os cadernos.

## IA (opcional)

O chat e a tradução usam um destes programas instalados no seu computador, com a sua própria conta: Claude Code, Antigravity (Gemini) ou Codex. Sem nenhum deles, o resto do app funciona normalmente, e o painel da IA mostra como instalar.
