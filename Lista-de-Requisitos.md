## Requisitos Funcionais (RF)
Descrições das ações que o sistema deve realizar

### Autenticação e Usuários

* RF01 - Simulação da Base Institucional (Mock IFC): O sistema deve conter um banco de dados ou módulo simulado representando o "Sistema Interno do IFC" para validar dados de estudantes e servidores durante o fluxo de cadastro.

* RF02 - Validação Automática de Vínculo: O sistema deve consultar a base simulada do IFC e verificar se o CPF e a Matrícula informados coexistem e são válidos antes de liberar a conclusão do cadastro de Alunos/Servidores.

* RF03 - Autocadastro por Perfis: O sistema deve fornecer fluxos de cadastro distintos para Alunos/Servidores e Visitantes, permitindo que criem suas credenciais para gerenciar seus acessos ao campus.

* RF04 - Autopreenenchimento de Dados Oficiais: Ao validar com sucesso a matrícula com a base do IFC, o sistema deve preencher automaticamente os campos de Nome e Sobrenome no formulário, bloqueando-os para edição manual.

* RF05 - Autenticação Single Sign-On (Google OAuth): O sistema deve permitir que o usuário realize login ou unificação de conta através do provedor Google OAuth 2.0.

* RF06 - Listagem e Controle Hierárquico: O sistema deve fornecer rotas protegidas para listagem de usuários e triagem de dados no painel administrativo.

### Gestão de Veículos, Agendamentos e LPR

* RF07 - Cadastro e Vínculo de Frota: O usuário (Aluno/Servidor) deve poder cadastrar e desatribuir veículos de seu perfil, atualizando seu array de subdocumentos.

* RF08 - Agendamento de Visitas: O usuário com perfil Visitante deve poder agendar uma entrada futura informando obrigatoriamente a data, horário, motivo e os dados do veículo que utilizará.

* RF09 - Motor de Simulação LPR (Robô de Tráfego): O sistema deve possuir um módulo simulador de câmera LPR capaz de gerar passagens aleatórias de veículos (placa, marca, modelo, cor e sentido de entrada/saída) para testar o comportamento prático da guarita.

* RF10 - Padronização de Marcas e Modelos: O formulário de cadastro de veículos deve utilizar uma estrutura mapeada de marcas e modelos reais (com fallbacks seguros contra campos indefinidos) para evitar inconsistências nos dados textuais.

### Portaria, Escalas e Auditoria

* RF11 - Gestão de Operadores e Escalas: O Administrador deve ser capaz de cadastrar operadores (guardas) e criar escalas de horários para a guarita, validando a não-interseção de intervalos.

* RF12 - Registro Automatizado de Passagens (Auditoria): O sistema deve registrar e salvar cada leitura do motor LPR no banco de dados, atrelando o evento automaticamente ao guarda em escala ativa no momento exato do evento.

* RF13 - Painel de Controle em Tempo Real: O painel da guarita deve atualizar instantaneamente as estatísticas de vagas, alertas de veículos não autorizados e histórico de passagens recentes sem a necessidade de recarga manual da página.

## Requisitos Não Funcionais (RNF)
Descrições das qualidades e restrições do sistema.

* RNF01 - Persistência NoSQL (MongoDB): O sistema deve utilizar o banco de dados MongoDB para o armazenamento permanente e gerenciamento flexível dos documentos e subdocumentos da aplicação.

* RNF02 - Criptografia de Credenciais: As senhas de acesso direto criadas pelos usuários devem ser obrigatoriamente transformadas em hashes criptográficos utilizando a biblioteca bcrypt antes de persistirem no banco de dados.

* RNF03 - Comunicação Reativa e Sincronizada: O sistema deve garantir que as atualizações de fluxo de veículos e vagas na tela do guarda ocorram de maneira imediata (recalcadas via Aggregation Framework do MongoDB e disparadas reativamente pelo frontend via eventos ou fluxos contínuos).

* RNF04 - Isolamento por Contêineres (Docker): O ambiente completo da aplicação (Banco, API e App) deve ser conteinerizado utilizando Docker e Docker Compose, isolando as dependências e facilitando a implantação em desenvolvimento (dev) e simulação de produção.

* RNF05 - Persistência por Desatribuição (Soft Delete): A remoção de um veículo do perfil de um usuário não deve apagar o registro físico do banco de dados (o que quebraria históricos de auditoria), mas sim desvinculá-lo ou alterar seu status para inativo.

* RNF06 - Controle de Acesso Baseado em Papéis (RBAC): O ecossistema deve implementar rotas protegidas por middlewares no backend e guardas de rotas (beforeEach) no frontend baseadas estritamente no perfil do usuário conectado (Admin, Guarda, Aluno, Servidor, Visitante).

* RNF07 - Tipagem Estrita e Segurança em Tempo de Compilação: O frontend e o backend devem utilizar TypeScript para mitigar erros em tempo de desenvolvimento, garantindo conformidade total de contratos de interfaces em objetos dinâmicos (como os gerados aleatoriamente pelo robô do LPR).