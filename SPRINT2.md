# Sprint 2 — LAPIS

**Projeto:** Plataforma de Gestão do Conhecimento e Aprendizagem ENADE — Engenharia da Computação  
**Identificador:** LAPIS  
**Grupo:** 6 — Arthur Paulo, Guilherme Adley e José Cleidson  
**Versão:** 0.1 — 04/12/2026  
**Situação:** proposta para revisão do grupo e validação com os interessados.

---

## 1. Apresentação

Este documento consolida os artefatos de análise e especificação elaborados para a Sprint 2 do projeto LAPIS: Visão da Demanda, requisitos funcionais, requisitos não funcionais, regras de negócio e especificação dos casos de uso.

A proposta é apoiar estudantes de Engenharia da Computação na organização dos estudos e na identificação de dificuldades de aprendizagem relacionadas ao ENADE, reunindo biblioteca de materiais, banco de questões, simulados, classificação por temas e competências e acompanhamento do desempenho. Professores e coordenação poderão utilizar informações autorizadas para orientar ações de reforço e acompanhar necessidades de aprendizagem.

**Situação da documentação:** os artefatos são propostas elaboradas pela equipe. Os fluxos e critérios ainda dependem de revisão do grupo e validação com estudantes, professores, coordenação e demais interessados. Não representam resultados de entrevistas, decisões institucionais aprovadas ou funcionalidades já implementadas.

## 2. Objetivos da Sprint 2

- Consolidar a compreensão do problema e do escopo proposto para o LAPIS.
- Detalhar os comportamentos esperados por meio dos requisitos funcionais.
- Definir características de qualidade e restrições por meio dos requisitos não funcionais.
- Registrar condições e políticas por meio das regras de negócio.
- Descrever as interações dos atores com a plataforma por meio dos casos de uso.
- Manter rastreabilidade entre demanda, requisitos, regras de negócio e casos de uso.
- Registrar decisões em aberto para orientar as próximas etapas.

## 3. Visão geral da demanda

### 3.1 Objetivo

Apoiar estudantes de Engenharia da Computação na organização dos estudos e na identificação de dificuldades de aprendizagem relacionadas ao ENADE, reunindo questões, simulados e materiais classificados por temas e competências. Permitir que professores e coordenação utilizem informações de desempenho para orientar ações de reforço e acompanhar necessidades de aprendizagem do curso.

### 3.2 Escopo proposto

- Biblioteca de conteúdos com busca e filtros por tema, competência e disciplina.
- Acervo de PDFs, resumos, links, videoaulas referenciadas e exercícios, conforme condições de uso e revisão.
- Banco de questões com origem, ano, componente e classificação temática.
- Associação de questões e materiais a temas, competências e disciplinas da grade curricular.
- Montagem e realização de simulados.
- Correção de questões objetivas e consulta a gabaritos comentados, conforme liberação.
- Acompanhamento do desempenho por tema.
- Indicação de materiais e atividades de reforço por professores autorizados.
- Controle de acesso conforme os perfis.
- Avaliação da importação assistida de provas em PDF, sempre com revisão humana.
- Avaliação da consulta à frequência histórica de temas nas provas cadastradas.

### 3.3 Fora do escopo inicial

- Atendimento a outros cursos além de Engenharia da Computação.
- Gestão de inscrições e pendências administrativas do ENADE.
- Previsão de temas de provas futuras ou garantia de melhoria de nota.
- Correção automática de questões discursivas.
- Integrações diretas com INEP, PreparaEdu ou sistemas da Unifor sem levantamento, autorização e especificação próprios.
- Tratar importação de PDF ou análise histórica como funcionalidades confirmadas antes da avaliação de viabilidade.

## 4. Atores

| ID | Ator | Responsabilidades previstas |
|---|---|---|
| AT-01 | Estudante | Consultar materiais, praticar questões, realizar simulados e acompanhar o próprio desempenho. |
| AT-02 | Professor | Gerenciar materiais e questões, montar simulados, acompanhar estudantes autorizados e indicar reforço. |
| AT-03 | Coordenador | Consultar resultados consolidados e participar da organização curricular. |
| AT-04 | Administrador | Gerenciar contas, perfis e permissões de acesso. |

A acumulação de papéis e a matriz detalhada de permissões ainda precisam ser validadas. O perfil de administrador não implica, por si só, acesso irrestrito a informações pedagógicas individuais.

## 5. Requisitos funcionais

Os requisitos funcionais descrevem os serviços e comportamentos que o sistema deverá oferecer. O detalhamento completo deve ser mantido em `requisitos-funcionais.md`.

| ID | Requisito |
|---|---|
| RF-01 | Autenticar usuários |
| RF-02 | Gerenciar perfis e contas |
| RF-03 | Consultar a biblioteca |
| RF-04 | Consultar um material |
| RF-05 | Gerenciar materiais do acervo |
| RF-06 | Gerenciar questões |
| RF-07 | Associar conteúdos ao currículo |
| RF-08 | Montar simulados |
| RF-09 | Realizar simulados |
| RF-10 | Finalizar e corrigir tentativas |
| RF-11 | Consultar gabarito comentado |
| RF-12 | Consultar desempenho individual |
| RF-13 | Consultar resultados consolidados |
| RF-14 | Indicar e consultar reforço |
| RF-15 | Importar prova em PDF com revisão |
| RF-16 | Consultar frequência histórica de temas |
| RF-17 | Praticar questões individualmente |

As prioridades são propostas para discussão. Os critérios de aceitação descrevem verificações futuras e não significam que as funcionalidades já foram implementadas ou testadas.

## 6. Requisitos não funcionais

Os requisitos não funcionais descrevem características de qualidade, restrições e condições para a futura implementação. O detalhamento completo deve ser mantido em `requisitos-nao-funcionais.md`.

| ID | Requisito |
|---|---|
| RNF-01 | Controle de acesso e autorização |
| RNF-02 | Proteção de credenciais e comunicação |
| RNF-03 | Usabilidade |
| RNF-04 | Acessibilidade |
| RNF-05 | Compatibilidade e adaptação de tela |
| RNF-06 | Integridade das respostas e dos resultados |
| RNF-07 | Rastreabilidade e qualidade dos conteúdos |
| RNF-08 | Desempenho |
| RNF-09 | Disponibilidade e recuperação |
| RNF-10 | Minimização e retenção de dados |

Um protótipo visual pode demonstrar navegação, acessibilidade, adaptação de tela e apresentação de informações. Segurança real, controle efetivo de permissões, persistência, integridade, desempenho medido e recuperação exigem implementação e testes técnicos.

## 7. Regras de negócio

As regras de negócio estabelecem condições e restrições que devem ser respeitadas pelas funcionalidades. O detalhamento completo deve ser mantido em `regras-de-negocio.md`.

| ID | Regra |
|---|---|
| RN-01 | Acesso conforme o perfil |
| RN-02 | Consulta de conteúdos publicados |
| RN-03 | Dados mínimos dos conteúdos |
| RN-04 | Revisão antes da publicação |
| RN-05 | Questões objetivas completas |
| RN-06 | Classificação curricular |
| RN-07 | Composição de simulados |
| RN-08 | Identificação e limite de tentativas |
| RN-09 | Encerramento de simulado |
| RN-10 | Correção conforme o gabarito da avaliação |
| RN-11 | Liberação do gabarito comentado |
| RN-12 | Proteção dos resultados individuais |
| RN-13 | Cálculo transparente de indicadores |
| RN-14 | Indicação de reforço por usuário autorizado |
| RN-15 | Revisão de questões extraídas de PDF |
| RN-16 | Frequência histórica baseada no acervo disponível |
| RN-17 | Separação entre prática individual e simulado |

## 8. Especificação dos casos de uso

A especificação detalhada dos casos de uso deve ser mantida em `especificacao-casos-de-uso.md`. A tabela abaixo consolida o catálogo de 16 casos:

| ID | Caso de uso | Atores | Requisitos |
|---|---|---|---|
| CDU-01.1 | Iniciar ou encerrar sessão | AT-01, AT-02, AT-03, AT-04 | RF-01 |
| CDU-01.2 | Gerenciar contas e perfis | AT-04 | RF-02 |
| CDU-02 | Consultar biblioteca | AT-01, AT-02 | RF-03, RF-04 |
| CDU-03 | Gerenciar acervo | AT-02 | RF-05 |
| CDU-04 | Gerenciar questões | AT-02 | RF-06 |
| CDU-05 | Associar conteúdos ao currículo | AT-02, AT-03 | RF-07 |
| CDU-06 | Montar e publicar simulados | AT-02 | RF-08 |
| CDU-07.1 | Praticar questões | AT-01 | RF-17 |
| CDU-07.2 | Realizar simulado | AT-01 | RF-09, RF-10 |
| CDU-07.3 | Consultar correção comentada | AT-01 | RF-11 |
| CDU-08.1 | Consultar desempenho individual | AT-01, AT-02 | RF-12 |
| CDU-08.2 | Consultar resultados consolidados | AT-02, AT-03 | RF-13 |
| CDU-09.1 | Indicar reforço | AT-02 | RF-14 |
| CDU-09.2 | Consultar indicações de reforço | AT-01 | RF-14 |
| CDU-10 | Importar questões de PDF | AT-02 | RF-15 |
| CDU-11 | Consultar frequência histórica | AT-01, AT-02 | RF-16 |

Cada caso de uso deve apresentar: atores, rastreabilidade, pré-condições, fluxo principal, fluxos alternativos e de exceção, pós-condições e pendências. A importação de PDF e a frequência histórica permanecem funcionalidades em avaliação.

## 9. Histórico de versões

| Data | Versão | Alteração | Responsável |
|---|---|---|---|
| 04/12/2026 | 0.1 | Consolidação da documentação da Sprint 2: visão geral, catálogos de requisitos e regras, casos de uso, pendências e organização do repositório. | Grupo 6 — revisão do grupo pendente |
