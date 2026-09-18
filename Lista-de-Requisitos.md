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

### Melhorias de Usabilidade e Acessibilidade

* RF14 - Design Responsivo e Modo Escuro/Claro: O sistema deve adaptar a interface do painel da guarita e das telas do usuário para dispositivos móveis e desktops, disponibilizando alternância entre temas (Dark/Light Mode) para facilitar a leitura noturna pelos operadores da portaria.

* RF15 - Interface Simplificada de Liberação Manual: O painel da guarita deve dispor de um botão de ação rápida (1-clique) para liberação emergencial de veículos não identificados, solicitando apenas um motivo rápido e registrando a exceção.

* RF16 - Notificações em Tempo Real aos Usuários: O sistema deve enviar alertas instantâneos (push ou in-app) aos estudantes, servidores e visitantes sobre confirmações de agendamento, entrada/saída do seu veículo ou pendências no cadastro.

### Sistema de Tiers (Divisão de Features)

* RF17 - Gestão de Planos e Tiers: O Administrador deve poder criar, editar e atribuir níveis de acesso/módulos (ex: Gratuito, Padrão, Premium) que limitam ou liberam funcionalidades específicas do sistema.

* RF18 - Controle de Recursos por Tier: O sistema deve bloquear ou liberar dinamicamente rotas e ações no painel de acordo com o Tier da conta/unidade (ex: Tiers básicos acessam apenas registro manual; Tiers avançados acessam IA, Visão Computacional e relatórios avançados).

### Visão Computacional (Generalização para Câmeras Sem LPR)

* RF19 - Captura de Stream e Inferência de Imagem: O sistema deve processar o stream de vídeo (RTSP/WebRTC) de câmeras comuns (sem módulo LPR integrado), capturando frames continuamente para detecção de veículos.

* RF20 - Detecção e Reconhecimento de Placas via IA/OCR: O módulo de visão computacional deve identificar a região da placa na imagem (Object Detection) e extrair os caracteres textuais (OCR) de placas no padrão Mercosul e antigo.

* RF21 - Fallback e Enfileiramento de Captura: Caso a imagem da câmera esteja degradada ou com iluminação desfavorável, o sistema deve salvar o frame para reprocessamento e alertar a guarita para validação humana.

### Análise Inteligente e Insights com IA

* RF22 - Análise Preditiva de Lotação: O módulo de IA deve processar o histórico de passagens e projetar a ocupação estimada de vagas nos próximos horários e dias da semana, exibindo um gráfico preditivo no painel.

* RF23 - Detecção de Anomalias e Padrões Suspeitos: O sistema deve analisar os eventos de tráfego e emitir alertas automáticos ao identificar comportamentos atípicos (ex: veículo utilizando placas com trocas frequentes de horários fora do padrão de alunos/servidores, permanência excessiva no campus).

* RF24 - Geração de Relatórios e Resumos Executivos via IA: O Administrador deve poder solicitar relatórios automatizados gerados por IA, traduzindo métricas complexas de tráfego em resumos em texto sobre o fluxo do campus.

## Requisitos Não Funcionais (RNF)
Descrições das qualidades e restrições do sistema.

* RNF01 - Persistência NoSQL (MongoDB): O sistema deve utilizar o banco de dados MongoDB para o armazenamento permanente e gerenciamento flexível dos documentos e subdocumentos da aplicação.

* RNF02 - Criptografia de Credenciais: As senhas de acesso direto criadas pelos usuários devem ser obrigatoriamente transformadas em hashes criptográficos utilizando a biblioteca bcrypt antes de persistirem no banco de dados.

* RNF03 - Comunicação Reativa e Sincronizada: O sistema deve garantir que as atualizações de fluxo de veículos e vagas na tela do guarda ocorram de maneira imediata (recalcadas via Aggregation Framework do MongoDB e disparadas reativamente pelo frontend via eventos ou fluxos contínuos).

* RNF04 - Isolamento por Contêineres (Docker): O ambiente completo da aplicação (Banco, API e App) deve ser conteinerizado utilizando Docker e Docker Compose, isolando as dependências e facilitando a implantação em desenvolvimento (dev) e simulação de produção.

* RNF05 - Persistência por Desatribuição (Soft Delete): A remoção de um veículo do perfil de um usuário não deve apagar o registro físico do banco de dados (o que quebraria históricos de auditoria), mas sim desvinculá-lo ou alterar seu status para inativo.

* RNF06 - Controle de Acesso Baseado em Papéis (RBAC): O ecossistema deve implementar rotas protegidas por middlewares no backend e guardas de rotas (beforeEach) no frontend baseadas estritamente no perfil do usuário conectado (Admin, Guarda, Aluno, Servidor, Visitante).

* RNF07 - Tipagem Estrita e Segurança em Tempo de Compilação: O frontend e o backend devem utilizar TypeScript para mitigar erros em tempo de desenvolvimento, garantindo conformidade total de contratos de interfaces em objetos dinâmicos (como os gerados aleatoriamente pelo robô do LPR).

* RNF08 - Desempenho e Latência da Visão Computacional: O processamento da imagem capturada pelas câmeras sem LPR nativo e a conversão OCR devem ocorrer em um tempo total de resposta igual ou inferior a 1,5 segundo para garantir que a liberação da cancela ocorra fluidamente.

* RNF09 - Acurácia do Modelo de Visão Computacional: O modelo de detecção de veículos e OCR deve atingir uma precisão mínima de 92% de acerto (mAP / Accuracy) em condições normais de iluminação e visibilidade.

* RNF10 - Arquitetura de Microsserviços/Módulos Isolados para IA: O módulo de processamento de Visão Computacional e Inferência de IA deve rodar de forma isolada do backend principal (ex: em contêiner dedicado com uso de Python/OpenCV/TensorFlow/PyTorch) para evitar travamentos da API principal durante gargalos de processamento.

* RNF11 - Usabilidade e Acessibilidade (WCAG): A interface frontend deve atender aos critérios de acessibilidade da WCAG 2.1 (nível AA), oferecendo contraste de cores adequado, navegação via teclado e suporte a leitores de tela.

* RNF12 - Escalabilidade Dinâmica dos Tiers: A checagem de limites de Tiers deve utilizar estratégias de caching (ex: Redis) ou middlewares de alta performance para que a validação de permissões não aumente a latência das requisições do sistema.