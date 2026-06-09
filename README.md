# 📄 Editor de PDF

Um editor de PDF leve que roda direto no navegador — sem servidor, sem instalação, sem upload de arquivos. Basta abrir o HTML e começar a editar.

![zero dependências](https://img.shields.io/badge/zero--dependências-client--side-blue) ![Licença](https://img.shields.io/badge/licença-MIT-green)

## ✨ Funcionalidades

- **Editar texto existente** — clique em qualquer bloco de texto do PDF para editar no lugar
- **Inserir imagens** — adicione PNG ou JPG em qualquer posição da página; arraste para mover, redimensione pelo canto
- **Navegação por páginas** — barra lateral com miniaturas para troca rápida de página
- **Desfazer** — remove a última imagem inserida
- **Exportar** — baixa o PDF modificado com todas as alterações aplicadas

## 🚀 Como usar

Nenhuma instalação necessária. Basta abrir o `pdf-editor.html` em qualquer navegador moderno (Chrome, Edge, Firefox).

1. Clique em **Abrir PDF** e escolha um arquivo `.pdf`
2. Clique em qualquer texto da página para editá-lo
3. Mude para **🖼 Inserir imagem** para adicionar um PNG ou JPG
4. Clique em **⬇ Exportar PDF** para baixar o resultado

Também pode ser hospedado como página estática no GitHub Pages, Netlify, Vercel etc.

## 🛠 Como funciona

| Tarefa | Biblioteca |
|--------|------------|
| Renderizar páginas do PDF | [PDF.js](https://mozilla.github.io/pdf.js/) |
| Extrair texto com posições | PDF.js `getTextContent()` |
| Escrever e embutir no PDF | [pdf-lib](https://pdf-lib.js.org/) |

Os blocos de texto são extraídos do PDF com suas coordenadas e tamanho de fonte exatos. Uma `div` editável invisível é posicionada sobre cada bloco. Na exportação, os blocos modificados são cobertos com um retângulo branco e o novo texto é escrito na mesma posição. Imagens são embutidas na posição e tamanho definidos na tela.

> **Observação:** o texto editado é renderizado em Helvetica (fonte padrão do PDF). PDFs com fontes muito customizadas podem apresentar pequena diferença visual após a edição.

## 📦 Dependências (via CDN, sem instalação)

```
pdf.js   3.11.174   — https://cdnjs.cloudflare.com
pdf-lib  1.17.1     — https://cdnjs.cloudflare.com
```

Ambas são carregadas do cdnjs — para uso offline, substitua pelos arquivos locais.

## 📁 Estrutura do projeto

```
pdf-editor.html   # aplicação inteira em um único arquivo
README.md
```

## 📝 Licença

MIT — livre para usar, modificar e distribuir.
