# Zingen — Aplicativo de Karaokê (Estrutura Inicial)

Repositório com a estrutura inicial e os ativos visuais de uma landing page para o aplicativo de karaokê **Zingen**. Atualmente o projeto reúne os mockups de telas e ícones da interface, com o HTML (`<body>`) e as folhas de estilo em estágio inicial de implementação.

## Estrutura de Arquivos

| Caminho | Descrição |
| :--- | :--- |
| `index.html` | Documento HTML base com metadados, título (`zingen - karaokê`) e vínculo para `styles/index.css`. O `<body>` ainda está vazio, aguardando implementação da interface. |
| `styles/index.css` | Arquivo principal de entrada CSS, importando `global.css`. |
| `styles/global.css` | Folha de estilos global preparada para receber as regras e variáveis do projeto. |
| `assets/` | Mockups do aplicativo (`App mockups.png`, `Tela 1.png`, `Tela 2.png`, `Tela 3.png`) e imagem de destaque. |
| `assets/icons/` | Ícones vetoriais de funcionalidades e redes sociais (`Check.svg`, `GameController.svg`, `MagicWand.svg`, `MicrophoneStage.svg`, `MusicNotes.svg`, `UsersThree.svg`, Discord, TikTok, Instagram e X/Twitter). |

## Tecnologias Utilizadas

- HTML5
- CSS3

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/LeonardoPick/zingen.git
```

2. Abra o arquivo `index.html` no navegador ou utilize um servidor HTTP local conforme o desenvolvimento avançar:

```bash
python -m http.server 8080
```
