# Sobre o padrão de Commit

Este documento descreve as convenções de commit a serem seguidas para garantir um histórico de commits limpo, organizado e fácil de entender. A adoção desses padrões facilitará a comunicação e colaboração no projeto.


## 🎯 Objetivo

O objetivo deste padrão é garantir que os commits sejam bem categorizados, permitindo fácil identificação do tipo de mudança, a área afetada e o status da tarefa. Cada mensagem de commit deve seguir o formato: `[<tipo-commit> - <subtipo> - <status>] <mensagem>`

## ✍️ Estrutura da Mensagem de Commit

A estrutura de um commit deve seguir o formato:
`[<tipo-commit> - <subtipo> - <status>] <mensagem curta>`

- **tipo-commit**: A categoria da alteração (ex: `feature`, `fix`, `adjust`).
- **subtipo**: A área afetada pela mudança (ex: `ui`, `db`, `logic`).
- **status**: O status da tarefa, indicando se está em andamento ou concluída (ex: `incomplet`, `complet`).

---

## 🔤 Tipos de Commit

- **`feature`**: Introdução de uma nova funcionalidade ou recurso.
- **`fix`**: Correção de um bug ou erro no código.
- **`adjust`**: Alterações gerais no código, como refatorações ou ajustes sem mudança de comportamento.



## 🔧 Subtipos

Os subtipos indicam qual parte do sistema foi afetada pela mudança:

- **`ui`**: Mudanças na **interface gráfica** do usuário.

- **`db`**: Alterações no **banco de dados**.

- **`logic`**: Modificações na **lógica** do sistema.


## 📌 Status

O **status** indica o progresso da tarefa relacionada ao commit:

- **`incomplet`**: A tarefa ainda não está concluída. Pode ser usada durante o desenvolvimento da funcionalidade.
- **`complet`**: A tarefa foi concluída. Indica que a funcionalidade ou correção foi implementada e testada com sucesso.

---

## 📚 Exemplos de Commits

- **Adicionar uma nova funcionalidade (em andamento) na interface gráfica**:
`[feature - ui - incomplet] adicionar formulário de cadastro`

- **Corrigir bug na lógica do sistema (tarefa concluída)**:
`[fix - logic - complet] corrigir falha ao salvar dados do usuário`


- **Alterar a estrutura do banco de dados (tarefa não concluída)**:
`[adjust - db - incomplet] adicionar novo campo na tabela de pedidos`
