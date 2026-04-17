## Processo principal 1 - Interface de interação com usuários
* Cadastro de usuários - Client-Side:
  - Visitante
    - CPF como identificador;
    - Senha;
    - Nome;
    - Foto;
    - Documento com foto;
    - Carros (quer adicionar?):
      - Placa;
      - Modelo;
      - Cor;

  - Servidor/Aluno:
    - CPF como identificador;
    - Senha;
    - Matrícula/Identificador-Servidor;
    - Nome;
    - Foto;
    - Documento com foto;
    - Carros (quer adicionar?):
      - Placa;
      - Modelo;
      - Cor;

* Cadastro de usuários - Server-Side:
   - Administrador
      - role admin
   - Guarita
      - role guarita

* Login Visitantes:
  - Opção de fazer uma visita (refere-se a uma diária):
Seleciona um carro já cadastrado e a data da visita.
  - Opção de "ver meus carros":
Pode cadastrar carro (*interessante impor limite aqui*), atualizar ou excluir.
  - Opção de perfil - exibir informações e atualizar dados.
*Login Servidor/Aluno:
  - Opção de "ver meus carros":

## Processo principal 1 - Interface de interação com usuários
* O cadastro inicial no sistema exige a definição do tipo de usuário, utilizando o CPF como identificador para Visitantes, Servidores ou Alunos.

* Para completar o registro, independente do perfil, o usuário deve fornecer seu nome, senha, uma foto pessoal e anexar um documento oficial com foto. Para servidores/alunos deverá ser informado um número de matrícula/identificar-servidor.
* Durante o primeiro acesso ou na área logada, o usuário tem a opção de adicionar seus veículos, sendo obrigatório informar a placa, o modelo e a cor do carro.
* Após o login, o Visitante visualiza uma opção exclusiva para agendar uma visita (válida por uma diária), onde precisa apenas selecionar a data desejada e escolher um dos carros previamente vinculados à sua conta.
* A interface principal de todos os usuários (Visitantes, Servidores e Alunos) possui a seção "Ver meus carros", que permite adicionar novos veículos (com a previsão de impor um limite de cadastros - Garantia Contra Troll), além de atualizar ou excluir os automóveis existentes.
* O sistema conta com uma área de "Perfil" acessível logo após o login, permitindo que qualquer usuário visualize suas informações pessoais e faça a atualização dos seus dados cadastrais.
* Integração com o sistema do instituição referente a estudantes/servidores (Pensar como generalizar) - SER DER TEMPO.


## Processo principal 2 - Acesso Veicular
* Com a chegada de um veículo:
  - As câmeras LPR leem o veículo;
  - São extraídos dados como: Horário. placa e cor para formato JSON;
  - O JSON será analisado junto ao banco de dados usando Whitelist;
  - Se o veículo for encontrado:
    - A interface do segurança mostra o perfil e carro cadastrado do usuário encontrado para a validação humana com o veículo;
  - Se o veículo não for encontrado:
    - Cadastro simplificado (pode ser automatizado na rotina, exemplo: "carro não encontrado, redirecionando para registro simplificado", assim o sistema reutiliza as informações já recebidas pelas câmeras LPR para preencher os campos de horário, placa e cor, faltando somente o nome e documento do motorista - responsabilidade do segurança.)

## Processo principal 2 - Acesso Veicular
* Quando um veículo se aproxima da entrada, as câmeras LPR realizam a leitura automática do automóvel.

* Esse pacote de dados é enviado para análise e cruzado com o banco de dados do sistema, utilizando uma lógica de Whitelist para verificar a existência de um cadastro prévio.
* Caso o veículo seja identificado na base de dados, a interface do segurança exibe o perfil do usuário e as informações do carro, permitindo que ele faça apenas uma rápida validação visual (humana) para liberar o acesso.
* Se o veículo não for reconhecido, o sistema detecta a situação e redireciona automaticamente o painel do segurança para um formulário de cadastro simplificado de visitante.
* Para agilizar esse registro e evitar filas, o sistema reaproveita os dados que a câmera acabou de ler (horário, placa e cor) e já deixa esses campos preenchidos, restando ao segurança apenas a responsabilidade de registrar o nome e o documento do motorista.
