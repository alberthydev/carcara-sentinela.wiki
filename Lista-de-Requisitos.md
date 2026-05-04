# Análise de Requisitos

## Requisitos Funcionais (RF)
Descrições das ações que o sistema deve realizar

* RF01 - Mock de Dados (Admin): O sistema deve permitir a inserção manual de dados de estudantes (Nome, CPF, Matricula) para simular a base de dados do IFC

* RF02 - Validação de Identidade: O sistema deve consultar o banco de dados do "Sistema Interno do IFC" para verificar se o CPF e a Matrícula informados são válidos antes de liberar o cadastro

* RF03 - Autocadastro de Usuário: O sistema deve permitir que Visitantes, Alunos e Servidores realizem seu cadastro para acesso ao campus de veículo.

* RF04 - Integração de Dados Oficiais: Ao validar um Aluno ou Servidor, o sistema deve preencher automaticamente os campos de Nome e Sobrenome com os dados retornados do banco do IFC.

* RF05 - Upload de Perfil: O sistema deve permitir que o usuário defina uma foto de perfil (atualmente via URL/Nome do arquivo).

* RF06 - Criptografia de Senha: O sistema deve realizar o hash das senhas antes de armazená-las no banco de dados.

* RF07 - Listagem de Usuários: O sistema deve possuir uma rota para listar todos os usuários cadastrados (utilizado no Dashboard/Home).

* RF08 - Autenticação OAuth (SSO): O sistema deve permitir login via Microsoft (email institucional @estudante.ifc.edu.br), Google e Apple.

* RF09 - Agendamento de Visitas (Visitantes): O usuário visitante deve poder agendar uma entrada informando data, horário e motivo.

* RF10 - Gestão de Veículos: Usuários (Estudantes/Servidores/Visitantes) devem poder cadastrar, editar e "desatribuir" carros de seus perfis.

* RF11 - Consulta de Modelos (API Externa): O cadastro de veículos deve consumir uma API de modelos de carros para padronização.

* RF12 - Gestão de Operadores (Guarita): O Admin deve poder cadastrar o CPF do guarda e atribuir escalas de horário à guarita.

* RF13 - Relatórios de Passagem: O sistema deve registrar quais passagens ocorreram durante o turno de cada guarda específico para fins de auditoria.

## Requisitos Não Funcionais (RNF)
Descrições das qualidades e restrições do sistema.

* RNF01 - Persistência de Dados: O sistema deve utilizar o banco de dados MongoDB para armazenamento de permanentes das informações.

* RNF02 - Segurança de Acesso: Senhas não devem ser armazenadas em texto puiro, utilizando a biblioteca bcrypt para proteção.

* RNF03 - Responsividade da Interface: A interface deve fornecer feedbacks visuais imediatos para as ações do usuário.

* RNF04 - Disponibilidade da API: O backend deve ser conteinerizado para garantir consistência entre ambientes de desenvolvimento e produção.

* RNF05 - Validação de Input: O sistema deve validar formatos de arquivos (JPG, PNG) e complexidade de senha no lado do servidor.

* RNF06 - Integridade de Dados (Soft Delete): O sistema não deve excluir registros fisicamente do banco de dados (ex: carros), apenas alterar seu status para "inativo" ou "desatribuído".

* RNF07 - Hierarquia de Acesso (RBAC): O sistema deve implementar controle de acesso baseado em papéis (Admin, Guarda, Aluno/Servidor, Visitante).