# Layout Editor

Entre em `/jarl/entrar` e abra **Aparência → Layout Editor**. Enquanto você
estiver logado, toda página do site mostra também os atalhos **Jarl** e
**Layout Editor** no canto direito da barra de menu; o segundo abre o editor
na página que você está vendo.

<img src="https://raw.githubusercontent.com/brkihel/Heimdall-Nexus/main/.github/assets/editor.webp?v=1.0.0" alt="O Layout Editor com um texto selecionado e as ferramentas de Estilo abertas" width="100%">

A captura usa o site de exemplo neutro.

## Como funciona

A barra lateral acompanha o que você clica, como num construtor de páginas:

- **Início:** as seções da página. Escolha uma ou clique em qualquer coisa na
  página.
- **Algo selecionado:** só as ferramentas daquele elemento, com **← Voltar**
  para a lista de seções (Esc faz o mesmo). O caminho no topo
  (*Seção › Bloco › Texto*) seleciona um bloco maior. As ferramentas ficam em
  três abas:
  - **Conteúdo** — links, o destino de um botão e valores automáticos. O texto
    se escreve direto na página.
  - **Estilo** — negrito, itálico, sublinhado, fonte, tamanho, cor, borda,
    sombra e limpar formatação. As opções abrem dentro do próprio painel.
  - **Bloco** — subir ou descer, duplicar, adicionar um bloco antes ou depois,
    remover.
- **Atalhos do rodapé:** **Adicionar** (blocos para arrastar para a página e
  dados ao vivo do servidor), **Menu** (o menu do site) e **Página** (título,
  descrições para busca e compartilhamento, e versões). Os botões de tela
  mostram a largura de tablet e celular; **Ver ↗** abre a página publicada.

A ferramenta Link aceita âncoras da página, outras páginas do site, endereços
externos e e-mail. Os pontinhos ao lado das páginas longas acompanham as
seções sozinhos e não são editados.

## Salvar

Tudo fica em rascunho até **Salvar**. Desfazer e refazer valem para texto e
blocos. **Prévia** cria um link temporário para mostrar as mudanças antes de
publicar. A checagem ao salvar avisa sobre âncoras quebradas, blocos vazios e
imagens sem descrição. Cada publicação vira uma versão, que você vê e restaura
em **Página → Versões**; restaurar também vira uma versão, então dá para
desfazer.

## Menu do site

Clique na barra de menu da página ou use **Menu** no rodapé. Arraste um link
pela alça **⠿** para mudar a ordem; arraste para a direita para colocá-lo no
submenu do link de cima, para a esquerda para tirar. Clique no nome para
renomear ou tirar do menu, e use o olho para esconder. A barra de menu da
própria página mostra o resultado enquanto você edita; **Salvar menu** publica
em todas as páginas. O menu pode seguir as cores do site ou usar cores
próprias.

## Aparência

**Aparência → Configurações Globais** define a identidade do site inteiro:

- **Nome, slogan, rodapé e endereço do site.** Aparecem nas páginas feitas com
  os campos globais, nas abas do navegador e nos links compartilhados.
- **Logo, favicon e fundo.** O logo substitui o nome no topo da página
  inicial. O fundo é usado nas páginas vazias. Imagens SVG com scripts são
  recusadas.
- **Cores.** Uma tabela global com 14 cores vale para todas as páginas. Comece
  por uma paleta pronta e ajuste; a amostra mostra o resultado antes de salvar.

Páginas com layout próprio (uma página inicial personalizada, por exemplo)
guardam seus textos no layout; a tela lista quais campos são esses, e eles são
editados no Layout Editor. **Salvar e publicar** aplica tudo e republica o
site; os arquivos anteriores ficam guardados no servidor.

## Páginas

**Aparência → Páginas** lista as páginas do site, com **Editar** (abre o
Layout Editor), **Abrir** e **Remover**. Crie uma página a partir de um modelo:

- **Formato wiki:** índice lateral, seções, caixas de destaque e tabelas.
- **Página vazia:** só o topo, o fundo e o rodapé do site.

Escolha título e endereço (por exemplo `/regras/`). A página é publicada na
hora, com links para editá-la ou colocá-la no menu. **Remover** tira a página
do ar e guarda uma cópia do arquivo. A página inicial não pode ser removida.

O site inicial é um exemplo neutro. Troque os textos marcados como exemplo
antes de divulgar o seu.
