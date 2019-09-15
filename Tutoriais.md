# Front-end
## Preparação do ambiente
## Ambiente Windows
### Configurando Ambiente
Para configurar o ambiente no Windows instalaremos 2 dependências: Node e o Expo; bem como, o gerenciador de pacotes Chocolatey.

### Chocolatey
Para instalar o Node no Windows utilizaremos o gerenciador de pacotes do Windows, o Chocolatey. Que possibilita instalar dependências e ferramentas no sistema através de linha de comando.

Abra o Prompt de Comando ou PowerShell como Adminstrador utilizando Windows + X.

![Tutoriais](https://user-images.githubusercontent.com/53804505/64893676-0cad7c00-d64e-11e9-9c0b-e297be1a1e43.png)

### Caso tenha escolhido prompt de comando:

`$ @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"`

### Caso tenha escolhido powershell

$ Get-ExecutionPolicy

Se aparecer como retorno a palavra "restricted", execute o próximo passo em seu terminal, caso não apareça, pule para o passo seguinte.

$ Set-ExecutionPolicy AllSigned

Use este comando para instalar o Chocolatey:

$ Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

Agora, verifique se o Chocolatey foi instalado com sucesso digitando no terminal:

$ choco

### Instalando o Node.

$ choco install -y nodejs.install

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.

### Instalando o CLI
Agora com as dependências instaladas, vamos instalar o CLI (Command Line Interface) do Expo que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

$ npm install -g expo-cli

Bom, se tudo deu certo, será possível executar o seguinte comando, que vai retornar a versão do Expo instalada:

$ expo --version

## Ambiente Linux
### Configurando Ambiente
Para configurar o ambiente no Windows instalaremos 2 dependências: Node e o Expo.

### Instalando o Node.

$ sudo apt install nodejs

Em seguida será necessário instalar o gerenciador de pacotes do Node, o npm, por meio do seguinte comando:

$ sudo apt install npm

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.

### Instalando o CLI
Agora com as dependências instaladas, vamos instalar o CLI (Command Line Interface) do Expo que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

$ npm install -g expo-cli

Bom, se tudo deu certo, será possível executar o seguinte comando, que vai retornar a versão do Expo instalada:

$ expo --version

## Ambiente macOS
### Configurando Ambiente
Para configurar o ambiente no macOS instalaremos 2 dependências: Node e o Expo; bem como o gerenciador de pacotes Homebrew.

### Instalando Homebrew

O Homebrew é um gerenciador de pacotes para OS X muito famoso e útil. Vamos instalá-lo em nosso sistema como seguinte comando:

$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

### Instalando o Node.

Com o Homebrew já instalados usaremos ele para instalar o Node, com o seguinte comando:

$ brew install node

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.

### Instalando o CLI
Agora com as dependências instaladas, vamos instalar o CLI (Command Line Interface) do Expo que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

$ npm install -g expo-cli

Bom, se tudo deu certo, será possível executar o seguinte comando, que vai retornar a versão do Expo instalada:

$ expo --version

## Hello, World!
A criação de um projeto Expo e execução do mesmo é feita de forma similar em todos os tipos de sistemas operacionais listados acima. 

1. No seu terminal de preferência digite o comando a seguir, ele cria um projeto Expo em uma pasta com o nome especificado depois de "init", que também será seu apelido. 

$ expo init nome-projeto

2. Em seguida o CLI perguntará qual o Template desejado para o projeto, selecionaremos o "blank" já que é um template limpo. 

3. O próximo passo é digitar um Nome de Exibição para o app. 

4. Por último, será perguntado se deseja usar o Yarn para instalar as dependências do projeto (o Yarn, assim como o npm, é um gerenciador de dependências). Se o Yarn já estiver instalado em sua máquina você pode usá-lo se quiser. Se não tiver o Yarn, ou não quiser usá-lo selecione "n".

5. Com o projeto já criado e as dependências já instaladas, acesse a pasta do projeto e rode-o, seguindo os comando abaixo:

$ cd nome-projeto
$ expo start

Será aberta uma página no seu navegador com o QR Code que você pode usar para executar o Expo no seu celular, para isso é necessário baixar o aplicativo Expo disponível na Play Store e na App Store. Também é possível executar o aplicativo nos simuladores do Android e do iOS, no entanto preferimos usar um aparelho físico.

Com o aplicativo baixado no seu aparelho, basta abri-lo, ler o QR Code e o aplicativo começará a carregar no seu celular.

Para parar a execução volte ao terminal e use o atalho Ctrl + C, ou feche-o.

## Persistência.

# Back-end
## Preparação do ambiente (Python, Django, Django Rest Framework);
## Ambiente Windows
### Configurando Ambiente
Para configurar o ambiente no Windows instalaremos 2 dependências: Python e o Django; bem como, o gerenciador de pacotes Chocolatey.

### Chocolatey
Para instalar o Node no Windows utilizaremos o gerenciador de pacotes do Windows, o Chocolatey. Que possibilita instalar dependências e ferramentas no sistema através de linha de comando.

Abra o Prompt de Comando ou PowerShell como Adminstrador utilizando Windows + X.

![Tutoriais](https://user-images.githubusercontent.com/53804505/64893676-0cad7c00-d64e-11e9-9c0b-e297be1a1e43.png)

### Caso tenha escolhido prompt de comando:

$ @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"

### Caso tenha escolhido powershell

$ Get-ExecutionPolicy

Se aparecer como retorno a palavra "restricted", execute o próximo passo em seu terminal, caso não apareça, pule para o passo seguinte.

$ Set-ExecutionPolicy AllSigned

Use este comando para instalar o Chocolatey:

$ Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

Agora, verifique se o Chocolatey foi instalado com sucesso digitando no terminal:

$ choco

### Instalando o Python.

$ choco install -y Python3

Caso possua o Python já instalado em sua máquina, certifique-se que sua versão é superior à 2.

### Instalando o Django
Agora com o Python já instalado, vamos instalar o Django  que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

$ pip install django

## Ambiente Linux
### Configurando Ambiente
Para configurar o ambiente no Windows instalaremos 2 dependências: Node e o Expo.

### Instalando o Python.

$ sudo apt install python3

Em seguida será necessário instalar o gerenciador de pacotes do Node, o npm, por meio do seguinte comando:

$ sudo apt install pip3

Caso possua o Python já instalado em sua máquina, certifique-se que sua versão é superior à 2.

### Instalando o Django
Agora com o Python já instalado, vamos instalar o Django  que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

$ pip install django

## Ambiente macOS
### Configurando Ambiente
Para configurar o ambiente no macOS instalaremos 2 dependências: Node e o Expo; bem como o gerenciador de pacotes Homebrew.

### Instalando Homebrew

O Homebrew é um gerenciador de pacotes para OS X muito famoso e útil. Vamos instalá-lo em nosso sistema como seguinte comando:

$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

### Instalando o Python.

Com o Homebrew já instalados usaremos ele para instalar o Node, com o seguinte comando:

$ brew install python3

Caso possua o Python já instalado em sua máquina, certifique-se que sua versão é superior à 2.

### Instalando o Django
Agora com o Python já instalado, vamos instalar o Django  que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

$ pip install django

## Hello, World!
A criação de um projeto Django e execução do mesmo é feita de forma similar em todos os tipos de sistemas operacionais listados acima. 

1. No seu terminal de preferência digite o comando a seguir, ele cria um projeto Django em uma pasta com o nome especificado depois de "startproject", que também será seu apelido. 

$ django-admin startproject nome_projeto

2. Em seguida será necessário criar um ambiente virtual de execução da aplicação para que as dependências do projeto, e as versões do mesmo possam ser mantidas localmente para aquele projeto, ao invés de globalmente na máquina, o que poderia causar problemas no caso da execução de outros projetos com versões diferentes de dependências. Primeiro será necessário acessar a pasta do projeto. Os comandos a seguir dão conta das ativadas citadas anteriormente.

$ cd nome_projeto
$ python -m venv env

Uma pasta com o nome env será criada dentro da pasta do projeto. 

3. Agora será necessário ativar esse ambiente virtual, o que pode ser feito seguindo o comando abaixo de acordo com o tipo de sistema operacional:

$ env\Scripts\activate (Windows)

ou

$ source env/bin/activate (Linux e macOS)

Agora deve aparecer a marcação "(env)" no terminal antes do caminho.

4. Agora será necessário criar um arquivo com todas as dependências do projeto (até agora só o Django é necessário) e em seguida instalar essas dependências. Colocaremos apenas o nome do Django no arquivo e apenas ele será instalado, não confunda a instalação atual, no ambiente de desenvolvimento (env) com a instalação global, feita durante a preparação do ambiente. A criação do arquivo e instalação podem ser feitas da seguinte forma:

$ echo django >> requirements.txt
$ pip install -r requirements.txt

4. Com o Django instalado no ambiente virtual será possível iniciar o servidor Django e acessar a página inicial pelo navegador. Atenção, se o ambiente virtual estiver ativo e Django não estiver instalado no mesmo, não será possível iniciar o servidor.

$ python manage.py runserver

5. Com isso basta abrir o navegador e acessar localhost:8000, será aberta uma página padrão do Django informando que tudo está funcionando. 

Para parar a execução do servidor volte ao terminal e use o atalho Ctrl + C, ou feche-o. Para parar a execução do ambiente virtual feche o terminal ou use um dos comandos a seguir, de acordo com o sistema operacional:

$ env\Scripts\deactivate (Windows)

ou

$ source env/bin/deactivate (Linux e macOS)

## Persistência.