# AlgoBasics — Relatório do Projeto

> Disciplina: Projeto e Desenvolvimento de Software  
> Professora: Fabíola S. F. Pereira  
> Kick-off: 19/12/2025

---

## 1. Descrição do Sistema

O **AlgoBasics** é uma plataforma web colaborativa para estudo de algoritmos e estruturas de dados (DSA), inspirada no CP-Algorithms. O sistema permite que usuários leiam artigos técnicos com suporte a LaTeX e Markdown, filtrem conteúdo por tópico, votem nos artigos mais úteis e comentem com soluções e dúvidas.

**Tecnologias utilizadas:**
- Backend: Python + Django + Django REST Framework
- Frontend: React + TypeScript + Vite
- Banco de dados: PostgreSQL
- Controle de versão: Git + GitHub

---

## 2. Equipe e Papéis

| Integrante | Papel |
|---|---|
| `[Ítalo Capuzzo]` | Product Owner + Desenvolvedor |

---

## 3. Metodologia

O projeto foi desenvolvido seguindo o framework **Scrum**, com as seguintes práticas adotadas:

- **Sprints** de duração fixa, com início e fim nas datas definidas pela disciplina
- **Backlog** composto por histórias de usuário, quebradas em subtarefas com estimativa em story points
- **Scrum board** com 3 colunas: *Itens Pendentes*, *Em Andamento*, *Concluídos*
- **Cerimônias realizadas:** Sprint Planning, Sprint Review e Sprint Retrospective
- **Ferramenta de gestão:** Jira Software (`https://pds-2025-2.atlassian.net/`)

---

## 4. Números do Projeto

| Métrica | Valor |
|---|---|
| Data de kick-off | 19/12/2025 |
| Total de sprints | 4 |
| Total de histórias entregues | `[22]` |
| Produtividade média (histórias/sprint) | `[5]` |
| Total de story points entregues | `[71]` |

---

## 5. Sprints

### Sprint 1 — Ajustes Iniciais
**Período:** `[19/12/2025]` a `[06/02/2026]`

**Histórias:**
- Criação do repositório no GitHub
- Definição da linguagem e tecnologias
- Definição final do escopo do sistema
- Escrita e organização das histórias no backlog

**Histórias entregues:** `[4/4]`  
**Transbordos:** Nenhum

---

### Sprint 2 — `[Desenvolvimento inicial]`
**Período:** `[07/02/2026]` a `[20/02/2026]`

**Histórias planejadas:**
- `Como administrador eu gostaria de publicar artigos`
- `Como administrador eu gostaria de excluir artigos`
- `Como administrador eu gostaria de criar artigos`
- `Como administrador eu gostaria de editar artigos`
- `Como usuário eu gostaria de uma pagina inicial`
- `Como administrador eu gostaria de publicar artigos`
- `Como administrador eu gostaria de usar expressões matemáticas em LaTeX`
- `Como usuário eu gostaria de visualizar a página de artigos`

**Histórias entregues:** `[7/8]`  
**Transbordos:** `"Como administrador eu gostaria de usar expressões matemáticas em LaTeX"`

---

### Sprint 3 — `[Desenvolvimento intermediário]`
**Período:** `[21/02/2026]` a `[02/03/2026]`

**Histórias planejadas:**
- `Como administrador eu gostaria que os artigos publicados fiquem salvos`
- `Como usuário eu gostaria de uma pagina inicial com artigos`
- `Como administrador eu gostaria de um banco de dados`
- `Como administrador eu gostaria de criar e editar tags de artigos`
- `Como usuário eu gostaria de pesquisar artigos por tópico`
- `Como usuário eu gostaria de ter acesso aos tópicos disponíveis`
- `Como administrador eu gostaria de usar expressões matemáticas em LaTeX`

**Histórias entregues:** `[5/7]`  
**Transbordos:** `"Como usuário eu gostaria de pesquisar artigos por tópico" e "Como usuário eu gostaria de ter acesso aos tópicos disponíveis"`

---

### Sprint 4 — `[Desenvolvimento final]`
**Período:** `[03/03/2026]` a `[11/03/2026]`

**Histórias planejadas:**
- `Como usuário eu gostaria de pesquisar artigos por tópico`
- `Como usuário eu gostaria de um melhor design na página de artigos`
- `Como usuário eu gostaria de avaliar os artigos publicados`
- `Como administrador eu gostaria de um sistema de cadastro/login`
- `Como usuário eu gostaria de pesquisar artigos por tópico`
- `Como usuário eu gostaria de ter acesso aos tópicos disponíveis`

**Histórias entregues:** `[6/6]`  
**Transbordos:** `Nenhum`

---

## 6. Backlog Inicial vs Final

### Backlog Inicial (planejado no Sprint 1)

| ID | História | Story Points | Sprint |
|---|---|---|---|
| AB-1 | Configuração do repositório e ambiente | 2 | S1 |
| AB-2 | Definição de tecnologias | 1 | S1 |
| AB-3 | Listagem de artigos por tópico | 5 | S2 |
| AB-4 | Página individual de artigo com LaTeX | 8 | S2 |
| AB-5 | Sistema de tags e filtro por tópico | 5 | S2 |
| AB-6 | Cadastro e login de usuários | 8 | S3 |
| AB-7 | Upvote em artigos | 3 | S3 |
| AB-8 | Seção de comentários nos artigos | 6 | S4 |
| AB-9 | Envio de artigos por usuário | 8 | S4 |
| AB-10 | Criar/Excluir/Editar arquivos | 5 | S2 |

| `[AB-9+]` | `[histórias adicionais se houver]` | `[X]` | `[SX]` |

### Backlog Final

| ID | História | Status | Observação |
|---|---|---|---|
| AB-1 | Configuração do repositório e ambiente | ✅ Entregue | — |
| AB-2 | Definição de tecnologias | ✅ Entregue | — |
| AB-3 | Listagem de artigos por tópico | ✅ Entregue | — |
| AB-4 | Página individual de artigo com LaTeX | ✅ Entregue | — |
| AB-5 | Sistema de tags e filtro por tópico | ✅ Entregue | — |
| AB-6 | Cadastro e login de usuários | ✅ Entregue | — |
| AB-7 | Upvote em artigos | ✅ Entregue | — |
| AB-8 | Seção de comentários nos artigos | Não Entregue | — |
| AB-9 | Envio de artigos por usuário | Não Entregue | — |
| AB-10 | Criar/Excluir/Editar arquivos | ✅ Entregue | — |

> A maioria do planejado inicialmente foi executado. Houve apenas 2 histórias abandonadas ao longo do projeto.

---

## 7. Discussão sobre Transbordos
 
Durante o Sprint `2`, a história `"Como administrador eu gostaria de usar expressões matemáticas em LaTeX"` não foi finalizada dentro do prazo devido a complicações no desenvolvimento. A história foi transferida para o Sprint `[3]` e entregue sem maiores impactos.

Durante o Sprint `3`, as histórias `"Como usuário eu gostaria de pesquisar artigos por tópico" e "Como usuário eu gostaria de ter acesso aos tópicos disponíveis"` não foram finalizadas dentro do prazo devido a complicações no desenvolvimento. A história foi transferida para o Sprint `[4]` e entregue sem maiores impactos.

---

## 8. Repositório

- **GitHub:** `https://github.com/ItaloLRC/algobasics`
- **Jira:** `https://pds-2025-2.atlassian.net/`
