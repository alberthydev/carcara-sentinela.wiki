# Regras de Negócio (RN)
As leis que regem como o sistema opera e toma decisões.

## Autenticação e Gestão de Usuários

* RN01 - Unicidade de Identificação: Não podem existir dois usuários cadastrados com o mesmo CPF no banco de dados do Carcará.

* RN02 - Imutabilidade de Dados Validados: Uma vez que um Aluno ou Servidor é validado pelo banco de dados do IFC, os campos de Nome e Sobrenome tornam-se somente leitura (disabled) no frontend, impedindo alterações manuais que descaracterizem o vínculo institucional.

* RN03 - Fluxo de Validação Obrigatório: Alunos e Servidores só podem concluir o cadastro se a validação inicial de matrícula/vínculo com o banco de dados simulado do IFC for bem-sucedida.

* RN04 - Requisitos de Complexidade de Senha: A senha cadastrada para autenticação direta deve conter no mínimo 8 caracteres, incluindo obrigatoriamente letras maiúsculas, minúsculas, números e símbolos especiais.

* RN05 - Flexibilidade para Visitantes: Visitantes não passam pela validação de matrícula no sistema do IFC. O fluxo de cadastro deles é liberado para preenchimento manual direto de todos os dados pessoais e do veículo do agendamento.

* RN06 - Resiliência no Cadastro: O sistema deve permitir o reset da validação (através de um botão "Voltar") caso o usuário tenha digitado dados incorretos de matrícula ou CPF, limpando o estado e retornando à tela inicial de consulta.

* RN07 - Soberania dos Dados Institucionais: Os dados de identificação (Nome e Sobrenome) retornados pela base oficial do IFC possuem soberania absoluta sobre qualquer provedor de autenticação externo. O login via Google OAuth 2.0 serve estritamente como um mecanismo de autenticação (Single Sign-On) e validação de domínio, sendo terminantemente proibido sobrescrever ou substituir o nome do usuário previamente validado e registrado pelo sistema do IFC.

* RN08 - Validação de Domínio Institucional: O login ou vínculo via provedor OAuth 2.0 do Google deve ser restrito a e-mails institucionais legítimos do IFC para garantir a autenticidade automática do perfil acadêmico/funcional.

## Gestão de Portaria e Escalas (Guarita)

* RN09 - Rastreabilidade de Plantão (Vínculo de Escala): Toda passagem de veículo registrada pelo motor LPR deve ser automaticamente vinculada ao ID do guarda que estiver com uma escala ativa e confirmada no sistema no exato horário da leitura da placa.

* RN10 - Prevenção de Conflito de Horários: O sistema de administração não deve permitir a criação de escalas para um mesmo guarda que se sobreponham ou gerem interseção de horários (conflito de intervalos), garantindo a integridade dos relatórios de plantão.

* RN11 - Caráter Informativo e de Triagem: O sistema atua com foco em monitoramento, auditoria e automação logística; falhas de correspondência de placas ou cadastros desatualizados geram alertas visuais reativos no painel do guarda, mas o sistema mantém logs de ocorrência para tratamento humano posterior.

## Armazenamento, Motor LPR e Ciclo de Vagas (Novas & Ajustadas)

* RN12 - Armazenamento de Frota por Subdocumento: Os veículos de Alunos e Servidores são armazenados como um array de subdocumentos dentro do próprio registro do usuário no MongoDB para otimizar o tempo de busca e resposta do motor LPR. Os dados de agendamento de Visitantes ficam em uma coleção isolada devido ao seu caráter temporário.

* RN13 - Ciclo de Estados do Agendamento: O veículo de um visitante só pode circular pelo campus sob três estados estritos de ciclo de vida mapeados no banco: agendada (pré-acesso), em_andamento (veículo detectado na cancela de entrada e dentro do campus) e concluida (veículo detectado na cancela de saída e fora do campus).

* RN14 - Reatividade na Contagem de Vagas: A contagem de vagas ocupadas e disponíveis no painel principal deve ser atualizada em tempo real via Server-Sent Events (SSE) ou eventos customizados (emit), utilizando o Aggregation Framework do MongoDB para recalcular o estado do campus a cada entrada ou saída confirmada pelo motor LPR.

* RN15 - Consistência de Dados de Simulação: O módulo de simulação de tráfego de veículos (robô da câmera) deve obrigatoriamente atrelar modelos de veículos existentes apenas às suas respectivas marcas reais e fornecer fallbacks seguros contra campos indefinidos (undefined index), prevenindo falhas de quebra de interface no frontend.

### Usabilidade e Experiência do Usuário (UX/UI)

* RN16 - Continuidade Operacional Sem Bloqueio de Interface: Nenhuma ação assíncrona da interface (como processamento de imagens, chamadas de IA ou consultas de relatórios) pode travar a tela principal da guarita. Ações críticas de liberação e monitoramento manual de cancela devem permanecer interativas independentemente do estado do background.

* RN17 - Confirmação Dupla para Ações Destrutivas: Ações que alterem drasticamente o estado do sistema — tais como a desativação manual de um Tier, exclusão de escala de plantão ou invalidação em massa de agendamentos — exigem obrigatoriamente um fluxo de confirmação explicita com mensagem de alerta.

* RN18 - Notificação Reativa por Nível de Severidade: Os alertas gerados na guarita devem ser classificados em três níveis (Informativo, Atenção, Crítico). Avisos Críticos (ex: veículo clonado ou proibido detectado) exigem sinalização sonora/visual persistente que só é interrompida após confirmação manual do guarda em plantão.

### Gestão de Tiers e Limite de Funcionalidades

* RN19 - Soberania das Restrições do Tier Ativo: O sistema deve bloquear a execução de rotas e recursos no backend caso o Tier contratado pela instância/instituição esteja com a cota estourada ou não contemple a funcionalidade solicitada, independentemente do nível de permissão (RBAC) do usuário conectado.

* RN20 - Graciosidade na Degradação por Limite de Tier: Ao atingir o limite diário/mensal de chamadas dos serviços de IA ou de câmeras ativas permitido pelo Tier, o sistema não deve parar a operação da portaria; ele deve retornar automaticamente para o modo operacional básico (LPR convencional ou liberação manual), registrando um aviso de cota excedida.

* RN21 - Herança e Retenção de Dados no Downgrade: Em casos de alteração de um Tier superior para um inferior, o sistema não deve apagar os dados históricos gerados por funcionalidades avançadas (como análises preditivas passadas), mas deve bloquear a criação de novos registros e o acesso às telas analíticas exclusivas do Tier superior.

### Visão Computacional Generativa (Câmeras sem LPR Nativo)

* RN22 - Threshold Mínimo de Acurácia de Leitura: O motor de Visão Computacional só pode disparar a consulta e liberação automatizada de passagem se o índice de confiança (confidence score) da leitura dos caracteres da placa atingir no mínimo 85%. Leituras com acurácia inferior devem ser marcadas como suspeitas e direcionadas para validação manual do guarda.

* RN23 - Tratamento de Incerteza e Fallback Manual: Se o módulo de Visão Computacional detectar a presença de um veículo, mas não conseguir extrair os caracteres da placa (devido a iluminação, sujeira ou enquadramento ruim), o sistema deve abrir um chamado rápido no painel da guarita para que o operador faça a digitação manual, atrelando a imagem do frame ao registro.

* RN24 - Priorização de Leitura por Região de Interesse (ROI): Para otimizar o processamento computacional, o algoritmo de Visão Computacional deve analisar exclusivamente a Zona de Detecção (ROI) pré-configurada para o enquadramento de cada câmera, ignorando elementos fora da faixa de rolagem do veículo.

### Inteligência Artificial e Análise Avançada de Dados

* RN25 - Anonimização de Dados para Processamento de IA: Todos os dados enviados para APIs ou modelos externos de Inteligência Artificial para fins de análise preditiva ou geração de resumos devem passar por um processo de sanitização prévia, omitindo dados pessoais sensíveis (como CPF, nomes completos e telefones) e mantendo apenas identificadores anônimos e metadados operacionais.

* RN26 - Bloqueio de Decisão Autônoma Crítica por IA: Os modelos de Inteligência Artificial atuam exclusivamente em caráter consultivo e analítico. A IA não possui autoridade para bloquear de forma definitiva a entrada de um veículo ou alterar permissões de acesso de usuários sem o aval explicito ou ação direta de um operador humano/administrador.

* RN27 - Tolerância a Indisponibilidade de Serviços de IA: Falhas na conexão com serviços de IA (como queda de API de inferência ou tempo limite de resposta excedido) não devem afetar o fluxo principal de leitura LPR, cadastro de usuários ou registros de auditoria da guarita. O sistema deve registrar o erro em log e prosseguir com o fluxo normal.