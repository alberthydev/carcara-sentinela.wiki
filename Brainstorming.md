

# PROFESSOR: 
* Login via Facebook, completa o cadastro com os dados do cachorro e as fotos
* O campo de busca na parte superior fica vazio inicialmente (ver protótipo Plínio), o usuário coloca o interesse dele
* A página principal do sistema exibe um carrousel de alvos com as opções Voltar (apenas uma vez), Frente (verde - interesse, vermelho - sem interesse)
* Cadastra vários cachorros e no canto superior direito escolhe o perfil do cachorro que estará usando, após o login na primeira tela se tiver mais de um cachorro seleciona o perfil que estará usando no momento
* Quando haver interesse mutuo entre dentre cachorros libera uma opção de chat para os dois donos
* A condição para dar MATCH é apertar no verde para um determinado cachorro e o interesse ter sido recíproco
* No chat deve ter um botão "Não rola" onde clicado por um dos participantes mostra o desinteresse desistindo deste MATCH, deverá ser exibida uma janela com as opções de porque não quer o match
* Não vai ter segunda chance, quem for recusado e/ou selecionou o "Não rola" não é mais apresentado
* No cadastro do usuário deve ter uma opção de lista de cidades, podendo incluir 5 cidades
* Na tela de match aparecem os chats de todos os cachorros de um usuário, com uma identificação de qual cachorro está relacionado aquele match


* Gerado o artefato com desenhos e rabiscos levantados no brainstorming
https://docs.google.com/drawings/d/1urIqRrJYLNugdWPbKFx804Z5O7HLRwhXRy2pBd1tqyU/edit?usp=sharing


## Processo principal 1 - Interface de interação com usuários
* Cadastro de usuários:
- Visitante
  - CPF como indentificador;
  - Nome;
  - Foto;
  - Documento com foto;
  - Carros (quer adicionar?):
    - Placa;
    - Modelo;
    - Cor;
- Servidor/Aluno:
  - Matrícula como identificador;
  - Nome;
  - Foto;
  - Documento com foto;
  - Carros (quer adicionar?):
    - Placa;
    - Modelo;
    - Cor;

* Login Visitantes:
  - Opção de fazer uma visita (refere-se a uma diária):
Seleciona um carro já cadastrado e a data da visita.
  - Opção de "ver meus carros":
Pode cadastrar carro (*interessante impor limite aqui*), atualizar ou excluir.
  - Opção de perfil - exibir informações e atualizar dados.
*Login Servidor/Aluno:
  - Opção de "ver meus carros":
Pode cadastrar carro (*interessante impor limite aqui*), atualizar ou excluir.
  - Opção de perfil - exibir informações e atualizar dados.


## Processo principal 1 - Interface de interação com usuários
* O cadastro inicial no sistema exige a definição do tipo de usuário, utilizando o CPF como identificador para Visitantes e o número de Matrícula para Servidores ou Alunos.

* Para completar o registro, independente do perfil, o usuário deve fornecer seu nome, uma foto pessoal e anexar um documento oficial com foto.
* Durante o primeiro acesso ou na área logada, o usuário tem a opção de adicionar seus veículos, sendo obrigatório informar a placa, o modelo e a cor do carro.
* Após o login, o Visitante visualiza uma opção exclusiva para agendar uma visita (válida por uma diária), onde precisa apenas selecionar a data desejada e escolher um dos carros previamente vinculados à sua conta.
* A interface principal de todos os usuários (Visitantes, Servidores e Alunos) possui a seção "Ver meus carros", que permite adicionar novos veículos (com a previsão de impor um limite de cadastros), além de atualizar ou excluir os automóveis existentes.
* O sistema conta com uma área de "Perfil" acessível logo após o login, permitindo que qualquer usuário visualize suas informações pessoais e faça a atualização dos seus dados cadastrais.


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
