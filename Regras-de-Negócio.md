# Regras de Negócio (RN)
As leis que regem como o sistema opera e toma decisões.

* RN01 - Unicidade de Identificação: Não podem existir dois usuários cadastrados com o mesmo CPF no banco de dados do Carcará.

* RN02 - Imutabilidade de Dados Validados: Uma vez que um Aluno ou Servidor é validado pelo sistema IFC, os campos de Nome e Sobrenome tornam-se somente leitura (disabled), impedindo alterações manuais.

* RN03 - Fluxo de Validação Obrigatório: Alunos e Servidores só podem concluir o cadastro se a validação com o banco do IFC for bem-sucedida.

* RN04 - Requisitos de Senha: A senha deve conter no mínimo 8 caracteres, incluindo letras maiúsculas, minúsculas, números e símbolos especiais.

* RN05 - Diferenciação de Perfis: Visitantes não passam pela validação de matrícula e CPF no sistema IFC, sendo liberados para preenchimento manual direto de todos os dados.

* RN06 - Correção de Identidade: O sistema deve permitir o reset da validação (botão Voltar) caso o usuário tenha digitado dados incorretos, voltando ao estado inicial de consulta.

* RN07 - Escopo de Funcionalidade por Perfil:
    - Visitantes: Agendam visitas e gerenciam dados pessoais e veículos.
    - Alunos/Servidores: Gerenciam seus veículos vinculados ao acesso ao campus.
    - Admin: Gerencia usuários, guardas, escalas e relatórios globais.

* RN08 - Caráter Informativo: O sistema tem caráter de monitoramento e informação; nenhuma validação deve impedir fisicamente o acesso, apenas registrar a ocorrência.

* RN09 - Atribuição de Responsabilidade (Guarita): Toda passagem registrada deve ser automaticamente vinculada ao CPF do guarda que estiver em escala no horário da leitura da placa.

* RN010 - Validação de Domínio: O login via OAuth institucional deve ser restrito ao domínio @estudante.ifc.edu.br para garantir que o usuário seja de fato um aluno ativo.