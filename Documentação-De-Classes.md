# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.
<img width="1062" height="1240" alt="Cansei drawio" src="https://github.com/user-attachments/assets/500a4391-f8bb-42c4-9433-31066dc1c2e9" />


# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

| Classe | Descrição | Atributos Principais |
| :--- | :--- | :--- |
| **Pessoa** | Superclasse abstrata que representa qualquer pessoa envolvida no domínio do sistema. | id, nome, email, telefone, dataNascimento, cpf |
| **Usuario** | Superclasse abstrata (herda de Pessoa) que agrupa os usuários do sistema com permissões de gestão. | (Herda de Pessoa) |
| **Aluno** | Subclasse de Pessoa. Representa o estudante vinculado à instituição que cometeu a infração. | matricula |
| **Responsavel** | Subclasse de Pessoa. Representa o responsável legal pelo aluno. | parentesco |
| **Professor** | Subclasse de Usuario. Representa o docente que pode registrar ocorrências. | (Herda de Usuario) |
| **Coordenador** | Subclasse de Usuario. Responsável por validar infrações. | (Herda de Usuario) |
| **Diretor** | Subclasse de Usuario. Responsável por homologar infrações. | (Herda de Usuario) |
| **Infracao** | Representa o ato infracional cometido pelo aluno, contendo detalhes do ocorrido. | id, descricao, dataHora, local, evidencias, status, tipo |
| **Penalidade** | Representa a sanção disciplinar gerada a partir de uma infração. | id, descricao, tipo, dataAplicacao, prazo, status |
| **Notificacao** | Representa os avisos enviados pelo sistema sobre as infrações. | id, mensagem, dataHora, status |
| **Assinatura** | Registro da validação ou ciência de um usuário sobre um documento ou penalidade. | id, dataAssinatura, status |
| **Ciencia** | Registro de ciência (confirmação de leitura/entendimento) por parte do aluno ou responsável. | id, dataHora, ip, tipo |
| **Curso** | Representa o curso ao qual o aluno está vinculado. | id, nome |

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

| Classe | Atributo | Tipo | Descrição | Regras/Restrições |
| :--- | :--- | :--- | :--- | :--- |
| **Pessoa** | id | Long | Identificador único da pessoa no banco de dados. | Chave Primária (PK), Autoincremento |
| | nome | String | Nome completo da pessoa. | Obrigatório |
| | email | String | Endereço de e-mail para contato e login. | Obrigatório, Formato de e-mail válido |
| | telefone | String | Número de telefone para contato. | Máscara de telefone |
| | dataNascimento | Date | Data de nascimento da pessoa. | Obrigatório |
| | cpf | String | Cadastro de Pessoa Física. | Obrigatório, Único, Validar dígitos |
| **Aluno** | matricula | String | Código de matrícula do aluno na instituição. | Obrigatório, Único por curso |
| **Responsavel** | parentesco | String | Grau de parentesco com o aluno (ex: Pai, Mãe). | Obrigatório |
| **Curso** | id | Long | Identificador do curso. | Chave Primária (PK) |
| | nome | String | Nome do curso. | Obrigatório |
| **Infracao** | id | Long | Identificador único da infração. | Chave Primária (PK) |
| | descricao | String | Detalhamento do que ocorreu. | Obrigatório |
| | dataHora | DateTime | Data e hora exata da ocorrência. | Obrigatório, não pode ser futura |
| | local | String | Local onde ocorreu a infração. | Obrigatório |
| | evidencias | String | Links ou caminhos para arquivos de prova (fotos, etc). | Opcional |
| | status | StatusInfracao | Estado atual da infração (ex: EM_ANALISE). | Enum (EnumStatusInfracao) |
| | tipo | TipoInfracao | Classificação da gravidade (ex: LEVE, GRAVE). | Enum (EnumTipoInfracao) |
| **Penalidade** | id | Long | Identificador único da penalidade. | Chave Primária (PK) |
| | descricao | String | Descrição da punição aplicada. | Obrigatório |
| | tipo | TipoPenalidade | Tipo de sanção (ex: SUSPENSAO). | Enum (EnumTipoPenalidade) |
| | dataAplicacao | Date | Data em que a penalidade entra em vigor. | Obrigatório |
| | prazo | Integer | Duração da penalidade em dias (se aplicável). | Opcional, deve ser > 0 |
| | status | StatusPenalidade | Situação da penalidade (ex: ATIVA). | Enum (EnumStatusPenalidade) |
| **Notificacao** | id | Long | Identificador da notificação. | Chave Primária (PK) |
| | mensagem | String | Texto enviado na notificação. | Obrigatório |
| | dataHora | DateTime | Data e hora do envio. | Automático no envio |
| | status | StatusNotificacao | Estado do envio (ex: ENVIADA, FALHA). | Enum (EnumStatusNotificacao) |
| **Assinatura** | id | Long | Identificador da assinatura. | Chave Primária (PK) |
| | dataAssinatura | DateTime | Data e hora em que a assinatura foi realizada. | Automático |
| | status | StatusAssinatura | Estado da assinatura (ex: PENDENTE). | Enum (EnumStatusAssinatura) |
| **Ciencia** | id | Long | Identificador do registro de ciência. | Chave Primária (PK) |
| | dataHora | DateTime | Data e hora do registro de ciência. | Automático |
| | ip | String | Endereço IP de onde foi realizado o registro. | Obrigatório (Auditoria) |
| | tipo | TipoCiencia | Quem deu a ciência (ALUNO ou RESPONSAVEL). | Enum (EnumTipoCiencia) |