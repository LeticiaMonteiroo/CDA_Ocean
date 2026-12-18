# SIGI-Ocean — Requisitos Mínimos e Priorização do MVP

**Projeto:** Residência TIC 53 — Samsung Ocean / UnB  
**Unidade inicial:** Brasília  
**Horizonte de desenvolvimento:** 2 meses  
**Versão:** Proposta inicial para discussão com os orientadores

---

## 1. Objetivo do MVP

Desenvolver uma solução de automação para reduzir o trabalho manual da equipe responsável pela prestação de contas do Projeto Ocean em Brasília.

A primeira versão deverá aproveitar as ferramentas e os dados já existentes, principalmente Google Forms, Google Sheets e Google Drive, automatizando a coleta, organização, validação e geração de documentos.

O objetivo não é automatizar todas as metas imediatamente, mas desenvolver uma estrutura que permita iniciar com uma meta e um período de referência, validar o funcionamento e posteriormente expandir para outras metas.

### 1.1. Escopo inicial

O MVP deverá contemplar:

- Integração com as respostas dos Google Forms.
- Organização dos dados por meta e período.
- Download e organização dos arquivos enviados.
- Identificação de informações ausentes ou inconsistentes.
- Geração automatizada de documentos a partir de modelos existentes.
- Armazenamento organizado dos resultados no Google Drive.
- Acompanhamento do processamento e das pendências.

A revisão e aprovação final dos documentos continuarão sob responsabilidade da equipe.

### 1.2. Fora do escopo inicial

Não serão objetivos obrigatórios dos dois primeiros meses:

- Substituir o painel oficial do Samsung Ocean.
- Automatizar integralmente todas as metas do projeto.
- Desenvolver um modelo próprio de inteligência artificial.
- Automatizar completamente a emissão de certificados.
- Substituir todos os Google Forms existentes por uma nova interface.
- Eliminar a necessidade de revisão humana.
- Integrar sistemas externos sem autorização e documentação técnica.

---

## 2. Requisitos funcionais mínimos

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| RF01 | Integração com Google Forms | Obter respostas dos formulários por meio das planilhas vinculadas, sem necessidade de copiar manualmente cada resposta. | Must |
| RF02 | Identificação da meta e competência | Identificar a meta, o período de referência, a gestão responsável e a data de envio de cada resposta. | Must |
| RF03 | Consolidação de informações | Reunir os dados textuais e referências aos arquivos enviados em uma estrutura organizada. | Must |
| RF04 | Coleta de anexos | Localizar e obter automaticamente os arquivos enviados nos formulários, respeitando as permissões do Drive. | Must |
| RF05 | Organização dos arquivos | Criar ou utilizar pastas organizadas por meta e período, preservando os arquivos originais. | Must |
| RF06 | Padronização dos arquivos | Identificar tipos de documentos, aplicar nomes padronizados e registrar sua origem. | Should |
| RF07 | Validação dos dados | Identificar campos vazios, datas incompatíveis, competência incorreta, formatos inválidos e informações duplicadas. | Must |
| RF08 | Verificação de evidências | Conferir a presença dos documentos esperados para determinada meta e sinalizar arquivos ausentes ou incompatíveis com o tipo declarado. | Must |
| RF09 | Geração do Anexo 12 | Preencher automaticamente o modelo existente do Anexo 12 com as informações disponíveis, preservando sua formatação. | Must |
| RF10 | Geração assistida do relatório descritivo | Consolidar as informações e evidências para produzir uma versão inicial do Relatório Descritivo de Execução, utilizando IA quando necessário. | Should |
| RF11 | Validação e aprovação humana | Permitir que a equipe confira os documentos, identifique problemas e aprove ou solicite correções antes de considerá-los concluídos. | Must |
| RF12 | Armazenamento dos documentos finais | Salvar os documentos gerados e os arquivos originais na pasta correspondente do Google Drive. | Must |
| RF13 | Acompanhamento de processamento | Exibir o estado de cada meta e período: pendente, em processamento, com inconsistências, aguardando revisão ou concluído. | Should |
| RF14 | Histórico de processamento | Registrar quando os dados foram processados, quais documentos foram gerados e quais correções foram realizadas. | Should |

---

## 3. Requisitos não funcionais mínimos

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| RNF01 | Segurança e permissões | Utilizar autenticação e respeitar as permissões institucionais de acesso aos dados e arquivos. | Must |
| RNF02 | Integridade dos documentos | Preservar os arquivos originais enviados pelas gestões e evitar sobrescrever documentos sem autorização. | Must |
| RNF03 | Rastreabilidade | Permitir identificar a origem das informações utilizadas em cada documento gerado. | Must |
| RNF04 | Manutenibilidade | Organizar a solução em módulos, permitindo adicionar novas metas e modelos sem reconstruir todo o sistema. | Should |
| RNF05 | Portabilidade | Permitir exportar os dados estruturados e recuperar os documentos armazenados. | Should |

---

## 4. Priorização do desenvolvimento

A priorização considera impacto no trabalho atual, viabilidade técnica, dependências e possibilidade de entrega em dois meses.

### Prioridade 1 — Essencial para o MVP

| Ordem | Entrega | Requisitos relacionados | Resultado esperado |
|---|---|---|---|
| 1 | Integração com Forms e Sheets | RF01, RF02 | O sistema consegue localizar e identificar as respostas recebidas. |
| 2 | Consolidação dos dados | RF03 | As informações ficam organizadas por meta e período. |
| 3 | Coleta e organização dos anexos | RF04, RF05 | Os arquivos são obtidos e armazenados automaticamente no Drive. |
| 4 | Validação inicial | RF07, RF08 | A equipe recebe alertas sobre informações ausentes ou inconsistentes. |
| 5 | Geração do Anexo 12 | RF09 | O documento é preenchido automaticamente a partir dos dados consolidados. |
| 6 | Revisão e armazenamento | RF11, RF12 | A equipe consegue conferir e armazenar a versão final. |

### Prioridade 2 — Importante, mas pode entrar após o fluxo básico

| Ordem | Entrega | Requisitos relacionados | Resultado esperado |
|---|---|---|---|
| 7 | Padronização dos arquivos | RF06 | Os arquivos recebem identificação e nomenclatura consistentes. |
| 8 | Geração assistida do relatório | RF10 | O sistema prepara uma versão inicial do relatório descritivo. |
| 9 | Acompanhamento de processamento | RF13 | A equipe visualiza pendências e o andamento de cada prestação de contas. |
| 10 | Histórico de processamento | RF14 | A equipe consegue consultar o que foi processado e alterado. |

### Prioridade 3 — Evolução futura

Os itens abaixo não são necessários para validar o primeiro MVP:

- Cadastro centralizado de pessoas, cursos, turmas e atividades.
- Banco de dados institucional abrangendo todas as metas.
- Interface própria para professores e gestores registrarem atividades.
- Consolidação de diferentes métodos de coleta de presença.
- Automação do fluxo de emissão e acompanhamento de certificados.
- Validação de conflitos de agenda durante o planejamento dos cursos.
- Integração autorizada com o painel oficial do Samsung Ocean.
- Expansão para todas as metas e indicadores do projeto.

---

## 5. Plano de desenvolvimento — 2 meses

| Período | Foco | Entregas |
|---|---|---|
| Semanas 1 e 2 | Entendimento e preparação | Escolha da meta piloto, análise de Forms, modelos oficiais, exemplos de respostas e estrutura de pastas. Definição das regras de validação. |
| Semanas 3 e 4 | Integração e organização | Integração com Forms/Sheets, identificação de respostas, coleta de anexos e organização automática no Drive. |
| Semanas 5 e 6 | Validação e documentos | Implementação das verificações, preenchimento automático do Anexo 12 e preparação dos documentos para revisão. |
| Semanas 7 e 8 | Testes e ajustes | Testes com dados reais autorizados, comparação com documentos já produzidos manualmente, correções e demonstração do MVP. |

**Meta de entrega:** ao final dos dois meses, a equipe deverá conseguir processar uma prestação de contas de uma meta e competência piloto, desde a coleta das respostas até a geração e organização dos documentos para revisão.

---

## 6. Escolha da meta piloto

A proposta é começar com **uma única meta e um único período de referência**.

A Meta 1.4 foi citada no mapeamento do processo como exemplo de formulário e documentação, mas sua escolha definitiva deverá considerar:

- Disponibilidade de respostas reais e arquivos de exemplo.
- Existência de documentos já concluídos e aprovados para comparação.
- Disponibilidade de um responsável para validar o resultado.
- Complexidade dos campos e evidências solicitados.
- Frequência com que o processo é executado.

Não é necessário que a primeira meta escolhida represente todas as outras. O importante é validar uma estrutura que possa ser reutilizada.

---

## 7. Arquitetura inicial proposta

A solução pode ser desenvolvida em módulos, sem exigir que todos sejam implementados de uma vez.

**Fluxo proposto:**

1. Google Forms e Google Sheets — fontes de entrada.
2. Módulo de integração — coleta respostas e referências aos arquivos.
3. Camada de processamento — organiza dados por meta e competência.
4. Módulo de validação — identifica campos ausentes, inconsistências e arquivos inválidos.
5. Módulo de documentos — preenche templates e prepara relatórios.
6. Google Drive — armazenamento de originais e documentos gerados.
7. Interface de acompanhamento — apresenta status, pendências e documentos para revisão.

### Banco de dados: é necessário?

A recomendação é não começar desenvolvendo uma estrutura complexa de banco de dados para todas as metas.

Para o piloto, podemos utilizar as planilhas vinculadas aos Forms como fonte de entrada e criar uma estrutura organizada de processamento, mantendo os arquivos no Drive.

Se o projeto evoluir para um sistema próprio com cadastro de pessoas, atividades, cursos, presenças, metas e histórico, um banco de dados será importante. Nesse cenário, a arquitetura deve permitir que ele seja incorporado sem perder os dados e as integrações já desenvolvidos.

### Inteligência artificial: é necessária?

A IA pode ser utilizada para analisar documentos, extrair informações de arquivos não estruturados e preparar o texto inicial dos relatórios.

Entretanto, regras objetivas — como verificar datas, campos obrigatórios, tipos de arquivo e duplicidades — devem ser implementadas por validações convencionais.

A IA não deve inventar informações ausentes nem aprovar automaticamente documentos de prestação de contas.

---

## 8. Critérios de sucesso do MVP

O MVP será considerado validado quando:

1. Conseguir coletar as respostas de uma meta e competência sem cópia manual.
2. Conseguir localizar e organizar os anexos correspondentes.
3. Identificar os principais erros e pendências definidos para o piloto.
4. Gerar o Anexo 12 preservando o modelo institucional.
5. Preparar o relatório descritivo, caso a etapa de IA seja implementada.
6. Permitir revisão humana antes da conclusão.
7. Armazenar os documentos finais e originais no local correto.
8. Demonstrar redução de tarefas manuais em comparação com o processo anterior.

---

## 9. Decisões pendentes de homologação

Antes de fechar o escopo de desenvolvimento, é necessário confirmar:

- A solução deverá apenas preparar e validar documentos ou poderá, futuramente, substituir alguma funcionalidade do painel oficial do Samsung Ocean?
- Existe autorização e possibilidade técnica de integração com o painel oficial?
- Quais modelos de documentos são obrigatórios e não podem ter sua estrutura alterada?
- Qual é a documentação oficial vigente que define as metas, os indicadores e as evidências exigidas?
- Quem será responsável por validar as regras e aprovar os documentos gerados?
- Qual meta e período serão utilizados no piloto?
- Quais dados podem ser processados por serviços externos de IA e quais devem permanecer exclusivamente no ambiente institucional?

**Observação:** os requisitos deste documento representam uma proposta inicial de desenvolvimento. A obrigatoriedade de campos, evidências, indicadores e regras deverá ser confirmada com a coordenação e com a documentação oficial vigente. O MVP não substitui os procedimentos institucionais de prestação de contas.
