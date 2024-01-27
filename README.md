# Spotify em React (Imersão Front-End)

> Versão em React da página inicial do Spotify, para treinar componentes por conta própria.

| | |
|---|---|
| **Origem** | Curso: Imersão Front-End, da Alura, continuado por conta própria |
| **Situação** | Pausado (2024) |
| **Tecnologias** | JavaScript · React 18 · Create React App · Font Awesome |
| **Versão original** | [alura-spotify](https://github.com/iProHugoo/alura-spotify) |

## Sobre o projeto

Na Imersão Front-End da Alura, a página inicial do Spotify foi feita com HTML, CSS e JavaScript puros. Este projeto é o passo seguinte: a mesma página, dividida em componentes React.

A aparência é a mesma. O que muda é a organização: em vez de um arquivo grande, cada parte da tela tem o próprio arquivo e o próprio estilo.

## O que já tem

| Componente | O que mostra |
|---|---|
| `Sidebar` | Menu lateral, com logo, biblioteca, playlists e idioma |
| `Header` | Topo, com as setas, o campo de busca e os botões de entrar |
| `Main` | Saudação e os 15 cartões por gênero |
| `Footer` | Faixa de inscrição do rodapé |

```mermaid
flowchart TD
    A[App] --> B[Sidebar]
    A --> C[Header]
    A --> D[Main]
    A --> E[Footer]
```

## O que falta

- Ligar a busca de artistas, que funciona na [versão original](https://github.com/iProHugoo/alura-spotify). Aqui o campo é só visual.
- Transformar os 15 cartões, hoje escritos um a um, em uma lista.
- Trocar o teste que vem pronto com o Create React App, que procura um texto que a página não tem.

## Estrutura de pastas

```
src/App.js              junta os componentes
src/Components/         uma pasta por componente
src/assets/icons/       ícones
src/assets/playlist/    imagens dos cartões
public/                 página que recebe o React
```

## Como rodar

**Precisa de:** Node.js.

```bash
npm install
npm start   # http://localhost:3000
```

Os comandos do `package.json` usam `SET`, do Windows. No Linux e no macOS, use:

```bash
NODE_OPTIONS=--openssl-legacy-provider npx react-scripts start
```

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
