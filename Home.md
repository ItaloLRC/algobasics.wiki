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
| Total de story points entregues | `[47]` |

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

<img width="1584" height="503" alt="{766D2AE9-4EF0-49DD-A2B0-55B2ACC110FE}" src="https://github.com/user-attachments/assets/0dff4128-b95f-475d-8b30-0929a0506726" />

> **Nota**: O desenvolvimento foi realizado de forma incremental ao longo das semanas, porém o registro das atividades no Jira foi consolidado ao final de cada sprint. Em projetos futuros, o registro diário será adotado para refletir com mais fidelidade o progresso real.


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

<img width="1642" height="566" alt="{188A297A-EFC2-44A8-96E2-3650FE4EA790}" src="https://github.com/user-attachments/assets/227795a4-9251-40ee-92b0-61830a69a1c7" />

> **Nota**: O desenvolvimento foi realizado de forma incremental ao longo das semanas, porém o registro das atividades no Jira foi consolidado ao final de cada sprint. Em projetos futuros, o registro diário será adotado para refletir com mais fidelidade o progresso real.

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

<img width="1641" height="587" alt="{D3FA971B-1D1D-4FDE-B032-C463E5B86146}" src="https://github.com/user-attachments/assets/f42eddab-dae2-49df-acf4-1e3f94a848ba" />

> **Nota**: O desenvolvimento foi realizado de forma incremental ao longo das semanas, porém o registro das atividades no Jira foi consolidado ao final de cada sprint. Em projetos futuros, o registro diário será adotado para refletir com mais fidelidade o progresso real.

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

<img width="1620" height="560" alt="{E669BE58-C862-47B2-97A9-F768F66A42F7}" src="https://github.com/user-attachments/assets/9b0a18b6-dcc3-477f-bc93-4a8cd4b49cf6" />

> **Nota**: O desenvolvimento foi realizado de forma incremental ao longo das semanas, porém o registro das atividades no Jira foi consolidado ao final de cada sprint. Em projetos futuros, o registro diário será adotado para refletir com mais fidelidade o progresso real.

---

## 6. Backlog Inicial vs Final

### Backlog Inicial (planejado no Sprint 1)

| ID | História | Story Points | Sprint |
|---|---|---|---|
| AB-1 | Configuração do repositório e ambiente | 1 | S1 |
| AB-2 | Definição de tecnologias | 1 | S1 |
| AB-3 | Listagem de artigos por tópico | 3 | S2 |
| AB-4 | Página individual de artigo com LaTeX | 2 | S2 |
| AB-5 | Sistema de tags e filtro por tópico | 4 | S2 |
| AB-6 | Cadastro e login de usuários | 5 | S3 |
| AB-7 | Upvote em artigos | 2 | S3 |
| AB-8 | Seção de comentários nos artigos | 6 | S4 |
| AB-9 | Envio de artigos por usuário | 8 | S4 |
| AB-10 | Criar/Excluir/Editar arquivos | 2 | S2 |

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
## 7. Apresentação do Software

- Página inicial
<img width="811" height="903" alt="{879E9A7A-FFC7-4278-BF72-F5A6DF496605}" src="https://github.com/user-attachments/assets/17534a8b-16cf-423b-8dcf-9b0e556c5320" />


- Sessão de artigos
<img width="865" height="904" alt="{08A60A27-A25C-4BD3-B6DC-2DAE6A0184E7}" src="https://github.com/user-attachments/assets/4d3870ee-d7b8-435f-a704-4cfcae3f08aa" />


- Artigo com LaTex
<img width="787" height="904" alt="{9627AB89-379E-4BF2-B193-91921E6EBE9C}" src="https://github.com/user-attachments/assets/b7b3bb9f-70e1-4d95-ac73-cf241d7835a4" />


- Filtragem por Tag
<img width="811" height="907" alt="{46A116D3-0321-48C4-950C-410852280D0F}" src="https://github.com/user-attachments/assets/208dbbdc-1184-44db-a467-23012abd5f76" />


- Página de Login/Cadastro
<img width="376" height="400" alt="{46808D78-736C-42A0-948F-D6DD5288DFEC}" src="https://github.com/user-attachments/assets/5270b1cc-f599-47ea-8ebb-114752cccd14" />


- Sistema de UpVote
<img width="177" height="69" alt="{6FD4519A-B1EA-4FC3-9D82-F15C17528A4F}" src="https://github.com/user-attachments/assets/4b392571-7ab2-4240-8a57-7d5b2a307bf9" />
<img width="228" height="85" alt="{75780204-50A6-48F2-961E-B20510EB8DFD}" src="https://github.com/user-attachments/assets/da7df9a3-c655-409e-89a3-e421bb31d5d9" />
<img width="276" height="92" alt="{AA85FF4A-8716-42C6-B3CE-03AA898F60EB}" src="https://github.com/user-attachments/assets/7221fc84-cc83-42db-8c91-f4113eb6159c" />


---

## 7. Repositório

- **GitHub:** `https://github.com/ItaloLRC/algobasics`
- **Jira:** `https://pds-2025-2.atlassian.net/`
