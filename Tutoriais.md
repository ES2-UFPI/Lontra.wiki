# Front-end
## Ambiente Windows
### Configurando Ambiente
Para configurar o ambiente no Windows instalaremos 2 dependências: Node e o Expo; bem como, o gerenciador de pacotes Chocolatey.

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
## Hello, World!;
## Persistência.