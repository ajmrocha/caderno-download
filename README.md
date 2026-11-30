# Caderno

Aplicativo de anotações para Windows, de visual limpo. Você escreve num editor visual, com o resultado final na tela, e o texto pode receber destaques, quadros, formas e setas, imagens e anotações. Há 42 temas e papéis de caderno. Uma IA instalada no seu computador pode responder perguntas e traduzir. Tudo fica guardado no seu PC.

![O Caderno com o tema Caderno: página com título, destaques, lista, quadro e anotação](docs/imagens/visao-geral.png)

## Baixar

**[Baixar o instalador (Caderno-instalador.exe)](https://github.com/ajmrocha/caderno-download/releases/latest/download/Caderno-instalador.exe)**

Ou, sem instalar: **[versão portátil (Caderno-portatil.zip)](https://github.com/ajmrocha/caderno-download/releases/latest/download/Caderno-portatil.zip)**, para usar num pendrive (veja [Versão portátil](#versão-portátil-sem-instalar)).

Os links sempre levam à versão mais nova. Todas as versões estão em [Releases](https://github.com/ajmrocha/caderno-download/releases).

## O que o Caderno faz

- **Cadernos e páginas:** vários cadernos na barra lateral, com páginas em abas, guardados sozinhos enquanto você escreve.
- **Destaques:** 19 tipos (marca-texto, giz, sublinhado, contorno, neon e outros), em várias cores e combináveis.
- **Quadros, linhas, formas e setas:** borda em volta de parágrafos, linha divisória e retângulos, elipses, linhas e setas desenhados sobre a página, presos ao texto.
- **Emojis e símbolos:** com busca em português, mais setas, formas e sinais para usar no meio do texto.
- **Imagens e anotações:** cole imagens com Ctrl+V e anote trechos, com a nota num balão.
- **Aparência:** 42 temas, cada um com a sua letra, cor da letra, cor do fundo, qualquer letra em qualquer tema e papel liso, pautado, quadriculado ou pontilhado, com o texto sempre na pauta.
- **Página em duas colunas:** como um livro, sem rolar a página.
- **Tradução:** original e tradução lado a lado, e a direita traduz sozinha o que você escreve na esquerda.
- **Perguntar à IA:** um chat ao lado da página, sobre a página ou um trecho, que também desenha diagramas e gráficos.
- **Arquivos:** abre Word, PDF, Markdown e texto, e exporta a página para PDF, Word e Markdown.

**Guia completo, com imagens:** [FUNCIONALIDADES.md](FUNCIONALIDADES.md)

![Paleta de destaques](docs/imagens/destaques.png)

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
