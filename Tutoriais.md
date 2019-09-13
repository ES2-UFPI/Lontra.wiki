# Front-end
## React-Native: preparação do ambiente no Windows;
### Sobre
React é um framework JavaScript criado pelo Facebook para facilitar a construção de interfaces de usuário. React Native, da mesma empresa, nos permite criar aplicações mobile nativas utilizando JavaScript, na lógica, e React, para estruturar as views.
### Configurando Ambiente
Para configurar o ambiente no windows instalaremos 4 dependências: Node, Python2, JDK e a SDK do android.
### Chocolatey
Para instalar as libs no windows utilizaremos o gerenciador de pacotes do windows, o chocolatey. Que possibilita instalar dependências e ferramentas no sistema através de linha de comando.

Abra o prompt de comando ou powershell como adminstrador utilizando windowns + x.
[IMG]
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

Instalando o Node, Python2 e a JDK8 (Java Development Kit 8).

$ choco install -y nodejs.install python2 jdk8

Caso possua o NodeJS já instalado em sua máquina, certifique-se que sua versão é superior à 7 e se possuir o JDK instalado em sua máquina, certifique-se que sua versão seja a 8.
### Hello, World!;
### Persistência.

- Back-end
* Preparação do ambiente (Python, Django, Django Rest Framework);
* Hello, World!;
* Persistência.