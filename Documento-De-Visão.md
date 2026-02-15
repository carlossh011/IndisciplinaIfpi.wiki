# 1. Escopo do Projeto
O sistema tem como objetivo acelerar e organizar o fluxo disciplinar, permitindo que infrações sejam registradas rapidamente pelos professores e comunicadas aos pais de forma automática, garantindo a conformidade com a Organização Didática do IFPI e reduzindo atrasos, papelada e problemas de comunicação.

# 2. Problema
O atual processo de registro de infrações é lento, manual e burocrático, resultando em atrasos que prejudicam a eficácia da ação disciplinar e a comunicação com os pais ou responsáveis.

## 2.1 Instrução do Problema
| O problema é | O processo de registro e comunicação das advertências é lento, manual e pouco eficiente. |
| :--- | :--- |
| **O que afeta** | Afeta professores, coordenação, direção e principalmente os pais, que recebem as informações com atraso. |
| **O impacto do problema é** | Pais ficam desinformados, as ações disciplinares perdem o efeito, professores acumulam papelada e o controle disciplinar perde eficácia. |
| **Uma solução seria** | Desenvolver um sistema digital onde professores possam registrar infrações diretamente e o fluxo de análise, ciência, assinaturas e conclusão ocorra de forma integrada e transparente. |

## 2.2 Problemas a serem resolvidos
| Problema | Descrição |
| :--- | :--- |
| **Atraso no registro das infrações** | O processo exige anotações manuais, deslocamento e validações demoradas. |
| **Professores sem acesso ao sistema** | Atualmente, docentes não conseguem registrar advertências diretamente no SUAP. |
| **Falta de notificação aos pais** | Pais ficam sabendo tarde demais ou dependem do aluno entregar o documento em casa. |
| **Falta de clareza no fluxo** | Não está claro para todos (pais, alunos, servidores) quais são as próximas etapas (ciência, assinaturas). |
| **Ausência de rastreabilidade** | Dificuldade em comprovar que pais e alunos tiveram ciência e que as autoridades assinaram. |
| **Dificuldade em identificar reincidências** | O processo manual não permite que o coordenador identifique rapidamente se um aluno já cometeu outras infrações. |
| **Processo burocrático** | Excesso de papelada, deslocamento, etapas manuais e fluxos lentos. |

# 3. Descrição da Parte Interessada e do Usuário

- **Professores**
Registram infrações e acompanham o comportamento dos alunos. É o grupo mais impactado pela burocracia atual.

- **Coordenação**
Analisa infrações, define penalidades, identifica reincidências e controla o fluxo disciplinar.

- **Direção (De Ensino e Geral)**
Assina digitalmente as penalidades que exigem sua autorização e decide sobre ações disciplinares mais graves. Necessita de agilidade e organização.

- **Pais e Responsáveis**
Precisam dar ciência formal das infrações/penalidades e receber as comunicações rapidamente.

- **Alunos**
Têm sua conduta registrada e precisam da ciência formal sobre suas infrações.

- **Time de Desenvolvimento**
Responsável pela implementação e manutenção do sistema.

## 3.1 Resumo das Partes Interessadas
| Parte Interessada | Descrição | Função / Interesse no Sistema |
| :--- | :--- | :--- |
| **Professores** | Aplicam e registram advertências. | Registrar e acompanhar o status das infrações. |
| **Coordenação** | Analisa, aplica penalidades e gerencia o fluxo. | Analisar infrações, definir penalidades com base na Organização Didática, identificar reincidências e encaminhar para as próximas etapas. |
| **Direção (Ensino/Geral)** | Responsável pela assinatura digital e decisões finais. | Assinar digitalmente as penalidades de sua competência, homologar e gerar relatórios. |
| **Pais e Responsáveis** | Devem ser informados e dar ciência formal. | Receber notificações, registrar ciência eletrônica e acompanhar o histórico disciplinar do aluno. |
| **Alunos** | Registrados no sistema e afetados pelas infrações. | Registrar ciência eletrônica e visualizar seu histórico disciplinar. |
| **Time de Desenvolvimento** | Responsáveis pelo desenvolvimento do sistema. | Criar, documentar e manter o sistema, garantindo suas funções. |

## 3.2 Resumo dos Usuários
| Usuário | Descrição / Acesso |
| :--- | :--- |
| **Professor** | Pode registrar infrações; anexar evidências; consultar histórico por aluno ou turma. |
| **Coordenação** | Analisa infrações pendentes; define a penalidade (advertência oral/escrita, suspensão, etc.); identifica reincidências; gera relatórios. |
| **Direção (Ensino/Geral)** | Assina digitalmente as penalidades de sua alçada; homologa o processo; gerencia usuários e categorias de infração/penalidade. |
| **Pais e Responsáveis** | Recebem notificações automáticas e acessam o sistema para registrar sua ciência eletrônica e consultam o histórico disciplinar do aluno. |
| **Alunos** | Acessam o sistema para registrar sua ciência eletrônica e visualizar suas próprias infrações. |

# 4. Visão Geral do Produto
## 4.1 Perspectiva do Produto
O produto será um sistema digital que implementa o fluxo de 5 etapas da Organização Didática, permitindo que professores registrem infrações e que o processo de análise, ciência e assinaturas ocorra de forma rastreável e transparente.

## 4.2 Resumo dos Recursos
* Registro rápido de infrações pelos professores, com anexo de evidências.
* Análise da infração pelo coordenador com definição da penalidade.
* Identificação automática de reincidências para auxiliar o coordenador.
* Registro de ciência eletrônica por parte do aluno e dos responsáveis.
* Fluxo de assinaturas digitais para coordenação e direção (de ensino e geral).
* Notificação instantânea aos pais e envolvidos a cada mudança de etapa.
* Histórico organizado por aluno.
* Redução de papelada e burocracia.
* Acesso controlado para cada nível (professor, coordenação, direção, pais, alunos).

# 5. Recursos do Produto (Funcionalidades)
| Recurso | Descrição |
| :--- | :--- |
| **Registrar Infração** | Permite que o professor registre uma infração com descrição, tipo, data, local e evidências. |
| **Notificações Automáticas** | Envia alertas automáticos aos pais, coordenação e direção sobre mudanças de status (nova infração, pendência de ciência, etc.). |
| **Analisar Infração e Definir Penalidade** | Permite ao coordenador visualizar a infração, verificar reincidências do aluno e escolher a penalidade (com base em sugestões do sistema). |
| **Registrar Ciência** | Permite que o aluno e seus responsáveis, via login ou link seguro, confirmem formalmente que tomaram ciência da infração/penalidade. |
| **Assinar Digitalmente** | Permite que as autoridades escolares (coordenação, direção de ensino, direção geral) assinem digitalmente o processo, conforme a gravidade da penalidade. |
| **Concluir Infração** | O sistema altera o status da infração para "Concluída" automaticamente após a ciência de todos e as assinaturas necessárias. |
| **Histórico Disciplinar** | Mantém o histórico de infrações por aluno, acessível para consulta e identificação de reincidências. |
| **Consulta Filtrada** | Permite consultar infrações por data, tipo, aluno, turma, status e usuário. |
| **Relatórios** | Gera relatórios mensais, por turma, por tipo de infração/penalidade. |
| **Controle de Permissões** | Controla o acesso conforme o nível do usuário (perfis). |

# 6. Casos de Uso
1. Registrar Infração
2. Notificar Interessados (Ator: Sistema)
3. Analisar Infração e Definir Penalidade
4. Registrar Ciência do Aluno
5. Registrar Ciência do Responsável
6. Assinar Digitalmente (Coordenação/Direção)
7. Consultar Histórico
8. Gerar Relatórios

## 6.1 Diagrama de Casos de Uso
<img width="850" height="552" alt="CasosdeUso-Página-3 drawio" src="https://github.com/user-attachments/assets/b9eb7b34-9adb-4ef9-a864-73a509294f70" />


## 6.2 Fluxo de Casos de Usos

### Registrar Infração
**Ator Principal:** Professor
**Atores Secundários:** Sistema

**Fluxo Básico:**
1. O caso de uso inicia quando o Professor seleciona a opção Registrar Infração.
2. O sistema exibe o formulário de registro.
3. O Professor informa os dados obrigatórios (aluno(s), descrição, tipo de infração, data, horário, local) e, opcionalmente, anexa evidências.
4. O Professor confirma o envio.
5. O sistema valida as informações.
6. O sistema salva a infração como "Comunicada".
7. O sistema dispara uma notificação para a coordenação e para os pais/responsáveis.
8. O caso de uso é encerrado.

**Fluxos Alternativos:**
* **Dados incompletos:** o sistema alerta o professor e solicita correção.
* **Erro no servidor:** o sistema informa a falha e não registra a infração.

### Analisar Infração e Definir Penalidade
**Ator Principal:** Coordenador
**Atores Secundários:** Sistema

**Fluxo Básico:**
1. O Coordenador acessa a lista de infrações com status "Comunicada".
2. O sistema exibe a lista de infrações aguardando análise.
3. O Coordenador seleciona uma infração.
4. O sistema exibe os detalhes da infração e identifica e exibe automaticamente o histórico de reincidências do aluno.
5. O sistema sugere possíveis penalidades com base no tipo de infração e nas regras da Organização Didática.
6. O Coordenador escolhe a penalidade aplicada (ex: Advertência por Escrito, Suspensão), registra a fundamentação e o prazo para ciência.
7. O sistema atualiza o status da infração para "Aguardando Ciência".
8. O sistema registra data e usuário que realizou a análise.
9. O fluxo termina.

**Fluxos Alternativos:**
* **Infração rejeitada pelo coordenador:** o sistema marca como "Arquivada" e solicita motivo ao Coordenador, notificando o professor.

### Registrar Ciência (Aluno/Responsável)
**Ator Principal:** Aluno ou Responsável
**Atores Secundários:** Sistema

**Fluxo Básico:**
1. O sistema envia um link de acesso para o aluno/responsável.
2. O ator acessa o link e se autentica (ou valida com token).
3. O sistema exibe os detalhes da infração e a penalidade definida.
4. O ator lê as informações e clica em "Confirmar Ciência".
5. O sistema registra a data, hora e IP da confirmação.
6. O sistema verifica se todos os envolvidos (aluno e seus responsáveis) já registraram ciência.
7. Se sim, o status da infração é alterado para "Aguardando Assinaturas".
8. O sistema notifica a coordenação sobre a conclusão da etapa de ciência.
9. O fluxo termina.

**Fluxos Alternativos:**
* **Responsável sem contato cadastrado:** sistema registra falha e informa ao Coordenador para ação manual.

### Assinar Digitalmente
**Ator Principal:** Coordenador / Direção de Ensino / Direção Geral
**Atores Secundários:** Sistema

**Fluxo Básico:**
1. O ator acessa a lista de infrações com status "Aguardando Assinaturas".
2. O sistema apresenta a lista, filtrando as que estão pendentes da sua assinatura (conforme regras de alçada).
3. O ator seleciona uma infração.
4. O sistema exibe o resumo completo do processo (infração, penalidade, ciências).
5. O ator confirma a assinatura digital.
6. O sistema registra a assinatura (data, usuário, cargo).
7. O sistema verifica se todas as assinaturas necessárias para aquela penalidade foram coletadas.
8. Se sim, o status da infração é alterado para "Concluída" e o processo é arquivado.
9. O sistema notifica o professor e os pais sobre a conclusão.
10. O caso de uso termina.

**Fluxos Alternativos:**
* **Assinatura negada:** o sistema registra o motivo e retorna o status para "Em Análise".

### Notificar Interessados
**Ator Principal:** Sistema
**Atores Secundários:** (Todos os usuários recebem)

**Fluxo Básico:**
1. Uma ação no sistema (ex: registro, mudança de status) dispara o processo.
2. O sistema identifica os destinatários (professor, coordenação, pais, etc.) com base na ação.
3. O sistema envia notificação automática (e-mail, SMS ou push) com a informação relevante e o link para ação, se necessário.
4. O sistema registra a data e o tipo da notificação no log.
5. O fluxo termina.

**Fluxos Alternativos:**
* **Falha no envio:** sistema tenta novamente e registra log do erro.

### Consultar Histórico e Gerar Relatórios
*(Fluxos permanecem os mesmos, apenas ajustando a terminologia para "infrações").*

# 7. Restrições
## 7.1 Restrições de Design
* Interface deve ser simples e fácil para uso rápido em sala de aula.
* Deve funcionar bem em computadores e celulares (design responsivo).
* Uso de linguagem clara para pais, alunos e professores.

## 7.2 Restrições de Segurança
* Apenas usuários autorizados podem acessar infrações.
* O processo de "ciência" deve ser inviolável e registrado (log de data, hora e IP).
* O módulo de assinaturas digitais deve garantir a autenticidade e integridade do documento assinado.
* Notificações devem ser enviadas de forma segura.

## 7.3 Restrições de Metodologia (Processos e Ferramentas)
* Deve integrar com ferramentas já utilizadas pela escola (como o SUAP), se possível.
* O registro de todas as ações deve ser auditável (mostrar quem fez, quando fez e o quê).
* O fluxo deve ser parametrizável para que a escola possa configurar quais cargos assinam cada tipo de penalidade.