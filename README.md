# 🔐 Simulação Educacional de Criptografia de Dados em Python: Entendendo e Prevenindo Ransomwares

## 📌 Sobre o Projeto

Este projeto tem como objetivo estudar conceitos de criptografia utilizando Python, simulando, em um ambiente controlado, algumas características de funcionamento de um ransomware.

A proposta é compreender como funciona a criptografia de arquivos, como uma chave pode ser utilizada para proteger informações e como realizar o processo inverso para recuperar os dados.

Além disso, o projeto aborda conceitos de monitoramento de eventos, comunicação por e-mail e transmissão de informações, permitindo compreender alguns comportamentos encontrados em ameaças digitais.

A parte prática busca desenvolver conhecimentos sobre segurança da informação, funcionamento de mecanismos de comunicação e medidas de prevenção contra ataques que possam comprometer arquivos pessoais ou confidenciais.

> **Importante:** Todo o projeto deve ser executado exclusivamente em um ambiente de laboratório, utilizando arquivos fictícios, dados simulados e contas de e-mail controladas pelo desenvolvedor. Não utilize documentos pessoais ou informações reais.

---

## 🛠️ Etapas de Desenvolvimento

### 1. Criação dos arquivos de texto
Inicialmente, serão criados dois arquivos `.txt` para simular informações que precisam de proteção:
- `dados_confidenciais.txt`: utilizado para armazenar informações fictícias e confidenciais.
- `senhas.txt`: utilizado para armazenar senhas fictícias, exclusivamente para fins educacionais.

Esses arquivos servirão como exemplos para estudar o processo de criptografia e recuperação de dados.

### 2. Criação do arquivo `sansoware.py`
Será criado o arquivo `sansoware.py`, responsável por demonstrar conceitos de criptografia de arquivos.

Nesse arquivo, serão estudadas funções relacionadas à geração de chaves, leitura de arquivos, identificação de arquivos em diretórios e criação de uma mensagem informativa sobre a simulação.

### 3. Importação das bibliotecas
Serão utilizadas as seguintes bibliotecas:
- `cryptography.fernet`: disponibiliza mecanismos de criptografia simétrica e descriptografia utilizando chaves.
- `os`: permite trabalhar com diretórios, caminhos e arquivos do sistema operacional.

### 4. Entendendo as funções do `sansoware.py`
O arquivo contém as seguintes funções:

| Função | Finalidade |
| :--- | :--- |
| `generate_key()` | Gera uma chave de criptografia utilizando Fernet e salva essa chave em um arquivo chamado `secret.key`. |
| `load_key()` | Realiza a leitura da chave de criptografia armazenada. |
| `encrypt_file()` | Demonstra o processo de criptografia do conteúdo de um arquivo. |
| `find_files_to_encrypt()` | Percorre os diretórios para identificar arquivos que fazem parte da simulação. |
| `create_ransom_note()` | Cria um arquivo de texto com uma mensagem demonstrativa de resgate. |
| `main()` | Organiza e executa as funções principais do programa. |

### 5. Criação do arquivo `.pyw`
Além dos arquivos `.py`, o projeto também poderá utilizar um arquivo com extensão `.pyw`.

A extensão `.pyw` é utilizada principalmente em sistemas Windows e permite executar scripts Python sem abrir automaticamente uma janela de console (terminal).

Sua principal finalidade neste projeto é possibilitar uma execução com interface gráfica, tornando a interação com o programa mais visual e acessível.

**Principais características:**
- Executa códigos escritos em Python.
- Não abre automaticamente a janela tradicional do terminal no Windows.
- Pode ser utilizado em aplicações com interfaces gráficas, como as desenvolvidas com a biblioteca `tkinter`.
- Permite iniciar o programa diretamente por meio de um clique duplo no arquivo.
- Não altera a lógica de programação nem os recursos disponíveis no código Python.

**Diferença entre `.py` e `.pyw`:**

| Extensão | Característica |
| :--- | :--- |
| `.py` | Executa o código Python normalmente, podendo abrir uma janela de console no Windows. |
| `.pyw` | Executa o código Python sem abrir automaticamente uma janela de console no Windows. |

> **Observação:** A extensão `.pyw` não transforma um programa em uma aplicação gráfica automaticamente. Para apresentar botões, janelas e outros elementos visuais, é necessário desenvolver uma interface gráfica utilizando ferramentas como `tkinter`.

### 6. Criação do arquivo `descriptografar.py`
Após estudar o processo de criptografia, será criado o arquivo `descriptografar.py`.

Seu objetivo é compreender como funciona a recuperação de informações utilizando a mesma chave empregada no processo de criptografia.

### 7. Entendendo as funções do `descriptografar.py`

| Função | Finalidade |
| :--- | :--- |
| `load_key()` | Carrega a chave utilizada anteriormente para criptografar os arquivos. |
| `decrypt_file()` | Realiza a descriptografia do conteúdo de um arquivo utilizando a chave correspondente. |
| `find_files_to_decrypt()` | Percorre os diretórios para identificar os arquivos utilizados na demonstração de recuperação. |
| `main()` | Organiza e executa as funções responsáveis pelo processo de descriptografia. |

### 8. Simulação de comunicação e envio de dados por e-mail
Outra etapa do projeto consiste em estudar como um programa pode estabelecer comunicação com um servidor de e-mail e transmitir informações geradas durante uma simulação em ambiente controlado.

Para essa demonstração, são utilizadas bibliotecas responsáveis pela comunicação com servidores SMTP, preparação de mensagens e agendamento de tarefas.

A proposta é compreender como determinadas ameaças digitais utilizam serviços legítimos de comunicação para transmitir informações a destinos externos.

No ambiente educacional, essa funcionalidade deve trabalhar exclusivamente com eventos de teclado simulados e dados fictícios, sem monitorar a digitação real do usuário.

#### Bibliotecas utilizadas

| Biblioteca | Finalidade |
| :--- | :--- |
| `pynput.keyboard` | Permite estudar a identificação de eventos do teclado em uma demonstração local controlada. |
| `smtplib` | Responsável pela comunicação com servidores de e-mail por meio do protocolo SMTP. |
| `email.mime.text` | Permite estruturar mensagens de texto para envio por e-mail. |
| `threading.Timer` | Permite estudar o agendamento de tarefas para execução em intervalos determinados. |

#### Configurações de e-mail
O projeto apresenta três parâmetros relacionados à comunicação:

| Parâmetro | Finalidade |
| :--- | :--- |
| `EMAIL_ORIGEM` | Identifica a conta de e-mail utilizada como remetente. |
| `EMAIL_DESTINO` | Identifica o endereço de e-mail autorizado a receber os relatórios da simulação. |
| `SENHA_EMAIL` | Representa a credencial de autenticação utilizada na conexão com o serviço de e-mail. |

> As credenciais devem ser mantidas protegidas, preferencialmente utilizando variáveis de ambiente, sem serem armazenadas diretamente no código ou publicadas no GitHub.

#### Entendendo as funções e os recursos

| Função ou recurso | Finalidade |
| :--- | :--- |
| `enviar_email()` | Demonstra a preparação e o envio de um relatório de texto por meio de um servidor SMTP. |
| `MIMEText()` | Estrutura o conteúdo textual que será utilizado na mensagem de e-mail. |
| `SMTP()` | Estabelece a conexão com o servidor responsável pelo envio das mensagens. |
| `starttls()` | Inicia uma conexão protegida por TLS durante a comunicação com o servidor. |
| `login()` | Realiza a autenticação da conta de e-mail. |
| `send_message()` | Realiza o envio da mensagem preparada. |
| `Timer()` | Demonstra o agendamento de tarefas periódicas. |
| `keyboard.Listener` | Permite estudar eventos de teclado em um ambiente de teste controlado. |

#### Funcionamento da comunicação
A simulação permite estudar as seguintes etapas:
1. Preparação de informações fictícias para compor um relatório.
2. Organização dos dados em formato de texto.
3. Preparação de uma mensagem de e-mail.
4. Estabelecimento de comunicação com um servidor SMTP.
5. Autenticação da conta de e-mail utilizada no laboratório.
6. Transmissão do relatório para um endereço previamente autorizado.
7. Estudo do agendamento de comunicações periódicas.

#### Objetivo educacional
Essa etapa busca demonstrar como ameaças digitais podem utilizar serviços legítimos de comunicação para transmitir informações a um servidor ou destinatário externo.

O estudo permite compreender:
- O funcionamento básico do protocolo SMTP.
- A comunicação entre aplicações e servidores de e-mail.
- A estruturação de mensagens eletrônicas.
- O agendamento de tarefas automáticas.
- Os riscos relacionados à transmissão não autorizada de informações.
- A importância da proteção de credenciais e dados confidenciais.

> **Importante:** A demonstração deve utilizar somente eventos de teclado simulados, sem capturar a digitação real do usuário, e relatórios fictícios enviados para uma conta de laboratório controlada pelo próprio desenvolvedor.

---

## 📚 Tecnologias e Ferramentas Utilizadas

- **Python:** linguagem de programação utilizada no desenvolvimento do projeto.
- **Biblioteca Cryptography:** utilizada para estudar criptografia simétrica com Fernet.
- **Biblioteca OS:** utilizada para manipulação de diretórios e caminhos de arquivos.
- **Biblioteca Pynput:** utilizada para estudar eventos de teclado em ambiente controlado.
- **Biblioteca Smtplib:** utilizada para estabelecer comunicação com servidores de e-mail.
- **Biblioteca Email MIME:** utilizada para estruturar mensagens de texto.
- **Biblioteca Threading:** utilizada para estudar o agendamento de tarefas.
- **Tkinter:** biblioteca utilizada para o desenvolvimento de interfaces gráficas, caso seja implementada no arquivo `.pyw`.
- **Visual Studio Code:** ambiente de desenvolvimento para escrever e executar os códigos.

---

## 🎯 O que estou aprendendo com este projeto?

Durante o desenvolvimento, serão explorados os seguintes conceitos:
- Fundamentos da criptografia simétrica.
- Geração e armazenamento de chaves criptográficas.
- Diferenças entre criptografia e descriptografia.
- Manipulação de arquivos utilizando Python.
- Leitura e escrita de arquivos em modo binário.
- Utilização de bibliotecas externas.
- Percorrimento de diretórios.
- Funcionamento básico de um ransomware.
- Desenvolvimento e execução de scripts `.py` e `.pyw`.
- Conceitos básicos de interfaces gráficas com Python.
- Identificação de eventos de teclado.
- Comunicação entre aplicações e servidores SMTP.
- Preparação e envio de mensagens por e-mail.
- Agendamento de tarefas automáticas.
- Importância da proteção de informações confidenciais.
- Estratégias de prevenção contra ataques cibernéticos.

---

## 🛡️ Como se proteger contra ransomwares e outras ameaças digitais?

O estudo também permite compreender a importância de algumas medidas preventivas:
- Manter backups atualizados dos arquivos importantes.
- Utilizar antivírus e ferramentas de proteção confiáveis.
- Evitar executar arquivos de origem desconhecida.
- Manter o sistema operacional e os programas atualizados.
- Não compartilhar informações confidenciais sem necessidade.
- Proteger chaves criptográficas e credenciais de acesso.
- Utilizar autenticação em dois fatores sempre que possível.
- Monitorar atividades suspeitas de comunicação de rede.
- Verificar permissões concedidas a aplicativos e programas.
- Evitar executar programas desconhecidos com privilégios administrativos.

---

## ⚠️ Aviso de Segurança

Este projeto possui finalidade exclusivamente educacional.

A simulação aborda conceitos associados ao funcionamento de ransomwares e outras ameaças digitais, mas deve ser realizada somente em ambiente isolado, com arquivos fictícios, eventos de teclado simulados e contas de e-mail controladas pelo desenvolvedor.

Nenhuma informação pessoal, senha real ou dado de terceiros deve ser coletado ou transmitido.

O objetivo é compreender os riscos envolvidos, estudar mecanismos de criptografia, comunicação e recuperação de dados, além de desenvolver conhecimentos para identificar e prevenir ameaças digitais.

---

## 🚀 Conclusão

Este projeto representa uma oportunidade de colocar em prática conhecimentos de Python e segurança da informação.

Ao estudar os processos de criptografia e descriptografia, comunicação por e-mail e identificação de eventos, é possível compreender melhor como determinadas ameaças digitais funcionam e quais riscos podem representar para os usuários.

Além disso, o desenvolvimento permite conhecer mecanismos utilizados na proteção de dados, compreender a importância da segurança das credenciais e identificar comportamentos que podem indicar atividades suspeitas.

> Conhecimento em cibersegurança não é apenas aprender como os ataques funcionam, mas principalmente entender como se proteger deles.