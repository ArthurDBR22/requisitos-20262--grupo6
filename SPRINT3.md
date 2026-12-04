# Sprint 3 — Pitch do projeto (Milestone M3)

**Período:** 24/11 a 30/11/2026
**Projeto:** Plataforma de Gestão do Conhecimento e Aprendizagem — ENADE (Engenharia da Computação)
**Grupo:** 6 · Requisitos e Modelagem de Sistemas · Unifor · 2026.2

## Objetivo

Apresentar o projeto de forma estruturada, demonstrando domínio da solução desenvolvida.

## Materiais

| Item | Onde |
|---|---|
| Slides do pitch (7 slides) | `pitch-plataforma-enade.pdf` *(exportar do deck e adicionar nesta pasta)* |
| Protótipo (dados fictícios, login simulado) | https://lapis-enade-computacao-g6.inspiringatoll.chatgpt.site |

**Contas de teste do protótipo:** `estudante@enade.demo`, `professor@enade.demo` e `admin@enade.demo`. A senha aparece na própria tela de login ("Ver contas para testar").

## Conteúdo do pitch

### 1. Problema
Pergunta central: como diagnosticar dificuldades e melhorar a aprendizagem?
- **Provas dispersas:** as provas do INEP ficam em PDFs soltos, sem organização por tema.
- **Sem relação com o currículo:** as questões não estão ligadas a competências nem à grade do curso.
- **Reforço sem direção:** sem dados por tema, é difícil saber onde agir e acompanhar resultados.

### 2. Público-alvo
- **Estudantes:** estudam, praticam questões, fazem simulados e acompanham o próprio desempenho.
- **Docentes:** gerem o acervo de materiais, acompanham a turma e indicam reforço.
- **Administração:** gere as contas e os acessos à plataforma.

### 3. Solução proposta
Um fluxo único, em três passos:
1. **Organizar:** materiais e questões por tema, competência e disciplina.
2. **Praticar:** questões comentadas e simulados com correção.
3. **Acompanhar:** desempenho do estudante e da turma, com reforço indicado pelo professor.

Os indicadores são descritivos e não representam uma nota oficial do ENADE. Integrações com PreparaEdu e com a Plataforma de Questões da Unifor são evolução futura, ainda a confirmar.

### 4. Funcionalidades principais
| Funcionalidade | Descrição |
|---|---|
| Biblioteca de conhecimento | Materiais por tema, competência e disciplina, com busca e filtros |
| Prática de questões | Questões comentadas, com conferência da resposta |
| Simulados | 20 questões em 60 minutos, com correção e histórico |
| Desempenho | Indicadores do estudante e da turma, sem identificar indivíduos |
| Reforço | O professor indica um material e o estudante o vê em "Meu reforço" |
| Gestão | O professor publica e retira materiais; o administrador ativa e desativa contas |

**Fora do protótipo atual (próxima versão):** gestão de questões e montagem de simulados pelo professor, definição de autor e revisor, proteção de grupos pequenos, relatórios exportáveis, identificação automática de lacunas e integrações.

### 5. Demonstração do protótipo
Roteiro seguido na apresentação:
1. Entrar com uma conta de teste.
2. **Estudante:** biblioteca, simulado e desempenho.
3. **Professor:** acervo, resultados da turma e indicação de reforço (que aparece em "Meu reforço" do estudante).
4. **Administrador:** contas de teste (ativar e desativar).

### 6. Benefícios e impacto
- **Estudantes:** treino direcionado, correção comentada e acompanhamento do próprio desempenho.
- **Docentes:** acervo organizado por tema e visão da turma para indicar reforço.

## Observações

- O protótipo usa material autoral e dados fictícios, salvos apenas no navegador. Não é publicação oficial do INEP.
- O login é uma simulação para apresentação, sem autenticação real.
