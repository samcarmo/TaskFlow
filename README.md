# TaskFlow

## Descrição
Projeto destinado ao desenvolvimento de uma aplicação para organização e gestão de tarefas durante o curso FullStack Developer da TwoFold ministrado pelo professor Fernando Bravo Figueroa

## Objetivo
A aplicação tem como objetivo apoiar na organização e gestão de tarefas.

## Funcionalidades a serem desenvolvidas
- Adicionar tarefas
- Consultar tarefas
- Marcar tarefas como concluidas


## Etapa 01
1. Desenvolver dois algoritmos em pseudocódigo:
    - Adicionar tarefa
    - Concluir tarefa
2. Criar um fluxograma que represente visualmente o algoritmo Adicionar tarefa apresentando inicio e fim do processo, principais operações, verificação do nome da tarefa e os possíveis caminhos para cada decisão.
2. Criar um fluxograma que represente visualmente o algoritmo Adicionar tarefa apresentando inicio e fim do processo, principais operações, verificação do nome da tarefa e os possíveis caminhos para cada decisão.

## Etapa 02 — Módulo 2 · Estrutura HTML

A página [index.html](index.html) reúne o formulário de criação e a lista de tarefas. Os links no cabeçalho permitem navegar entre as duas secções.

| Operação | Como aparece na página |
| --- | --- |
| Criar | Formulário com título, descrição, data limite e prioridade. Todos os campos são obrigatórios. |
| Consultar | Tabela com três tarefas de exemplo, uma concluída e duas pendentes. |
| Atualizar | Botão «Editar» e caixa de seleção «Concluída» em cada linha. |
| Eliminar | Botão «Eliminar» em cada linha. |

Nesta etapa, a interface é estática. O navegador valida os campos obrigatórios e permite marcar as caixas de seleção. O texto do estado permanece fixo e as alterações não são guardadas. O formulário ainda não tem um servidor para receber os dados.

### Como visualizar

1. Descarregue o projeto em **Code → Download ZIP** e extraia a pasta ou clone o repositório com `git clone https://github.com/samcarmo/TaskFlow.git`.
2. Abra o ficheiro `index.html` da pasta principal no navegador. Mantenha a pasta `assets` junto ao HTML para carregar os [estilos](assets/css/style.css).
3. Use **Tab** para percorrer os controlos e **Espaço** para marcar ou desmarcar uma tarefa. Para testar a validação, clique em **Adicionar tarefa** com o formulário vazio.