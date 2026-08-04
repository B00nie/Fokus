# Fokus

Projeto front-end de foco e produtividade com temporizador estilo Pomodoro e gerenciamento de tarefas. A aplicação alterna entre foco, descanso curto e descanso longo, reproduz sons de apoio e salva a lista de tarefas no navegador.

## Funcionalidades

- Temporizador com modos de foco, descanso curto e descanso longo.
- Play/pause do cronômetro com feedback sonoro.
- Música de ambiente com chave liga/desliga.
- Lista de tarefas com criação, edição, marcação automática de concluída e remoção.
- Persistência das tarefas no `localStorage`.
- Destaque visual do contexto atual da sessão.

## Tecnologias

- HTML5
- CSS3
- JavaScript

## Como executar

1. Abra o arquivo `index.html` no navegador.
2. Se preferir, use uma extensão como Live Server no VS Code.

Não há dependências externas nem etapa de build.

## Estrutura do projeto

- `index.html` - Estrutura principal da interface.
- `styles.css` - Estilos e variações visuais por contexto.
- `script.js` - Lógica do temporizador, áudio e troca de contexto.
- `script-crud.js` - CRUD das tarefas e integração com o `localStorage`.
- `imagens/` - Ícones, banners e elementos visuais.
- `sons/` - Arquivos de áudio usados na experiência.

## Observações

- O projeto é fictício e sem fins comerciais.
- As tarefas ficam salvas apenas no navegador em que foram criadas.