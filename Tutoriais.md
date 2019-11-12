# Sumário
**Front-end**
* Preparação do ambiente
1. [Ambiente Windows](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#ambiente-windows)
2. [Ambiente Linux](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#ambiente-linux)
3. [Ambiente macOS](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#ambiente-macos)
* [Hello, World!](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#hello-world)
* [Persistência](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#persist%C3%AAncia)
* [Testes](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#testes)

**Back-end**
* Preparação do ambiente
1. [Ambiente Windows](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#ambiente-windows-1)
2. [Ambiente Linux](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#ambiente-linux-1)
3. [Ambiente macOS](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#ambiente-macos-1)
* [Hello, World!](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#hello-world-1)
* [Persistência](https://github.com/ES2-UFPI/Lontra/wiki/Tutoriais#persist%C3%AAncia-1)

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

```cmd
$ @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```

### Caso tenha escolhido powershell

```powershell
$ Get-ExecutionPolicy
```

Se aparecer como retorno a palavra "restricted", execute o próximo passo em seu terminal, caso não apareça, pule para o passo seguinte.

```powershell
$ Set-ExecutionPolicy AllSigned
```

Use este comando para instalar o Chocolatey:

```powershell
$ Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

Agora, verifique se o Chocolatey foi instalado com sucesso digitando no terminal:

```powershell
$ choco
```

### Instalando o Node.

```cmd
$ choco install -y nodejs.install
```

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7 como comando a seguir.

```cmd
$ node --version
```


### Instalando o CLI
Agora com as dependências instaladas, vamos instalar o CLI (Command Line Interface) do Expo que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

```cmd
$ npm install -g expo-cli
```

Bom, se tudo deu certo, será possível executar o seguinte comando, que vai retornar a versão do Expo instalada:

```cmd
$ expo --version
```

## Ambiente Linux

### Configurando Ambiente
Para configurar o ambiente no Linux instalaremos 2 dependências: Node e o Expo.

### Instalando o Node.

```bash
$ sudo apt install nodejs
```

Em seguida será necessário instalar o gerenciador de pacotes do Node, o npm, por meio do seguinte comando:

```bash
$ sudo apt install npm
```

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.

```bash
$ node --version
```

### Instalando o CLI
Agora com as dependências instaladas, vamos instalar o CLI (Command Line Interface) do Expo que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

```bash
$ npm install -g expo-cli
```

Bom, se tudo deu certo, será possível executar o seguinte comando, que vai retornar a versão do Expo instalada:

```bash
$ expo --version
```

## Ambiente macOS
### Configurando Ambiente
Para configurar o ambiente no macOS instalaremos 2 dependências: Node e o Expo; bem como o gerenciador de pacotes Homebrew.

### Instalando Homebrew

O Homebrew é um gerenciador de pacotes para OS X muito famoso e útil. Vamos instalá-lo em nosso sistema como seguinte comando:

```bash
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
### Instalando o Node.

Com o Homebrew já instalados usaremos ele para instalar o Node, com o seguinte comando:

```bash
$ brew install node
```

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.

### Instalando o CLI
Agora com as dependências instaladas, vamos instalar o CLI (Command Line Interface) do Expo que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

```bash
$ npm install -g expo-cli
```

Bom, se tudo deu certo, será possível executar o seguinte comando, que vai retornar a versão do Expo instalada:

```bash
$ expo --version
```

## Hello, World!
A criação de um projeto Expo e execução do mesmo é feita de forma similar em todos os tipos de sistemas operacionais listados acima. 

1. No seu terminal de preferência digite o comando a seguir, ele cria um projeto Expo em uma pasta com o nome especificado depois de "init", que também será seu apelido. 

```bash
$ expo init nome-projeto
```

2. Em seguida o CLI perguntará qual o Template desejado para o projeto, selecionaremos o "blank" já que é um template limpo. 

3. O próximo passo é digitar um Nome de Exibição para o app. 

4. Por último, será perguntado se deseja usar o Yarn para instalar as dependências do projeto (o Yarn, assim como o npm, é um gerenciador de dependências). Se o Yarn já estiver instalado em sua máquina você pode usá-lo se quiser. Se não tiver o Yarn, ou não quiser usá-lo selecione "n".

5. Com o projeto já criado e as dependências já instaladas, acesse a pasta do projeto e execute-os seguindo os comando abaixo:

```bash
$ cd nome-projeto
$ expo start
```

Será aberta uma página no seu navegador com o QR Code que você pode usar para executar o Expo no seu celular, para isso é necessário baixar o aplicativo Expo disponível na Play Store e na App Store. Também é possível executar o aplicativo nos simuladores do Android e do iOS, no entanto preferimos usar um aparelho físico.

Com o aplicativo baixado no seu aparelho, basta abri-lo, ler o QR Code e o aplicativo começará a carregar no seu celular.

Para parar a execução volte ao terminal e use o atalho Ctrl + C, ou feche-o.

## Persistência
O React Native provê um sistema de armazenamento assíncrono, não criptografado e chave-valor, o AsyncStorage. Para usá-lo basta fazer a seguinte importação no arquivo que você deseja fazer a persistência de dados:

```JS
import { AsyncStorage } from 'react-native';
```

O AsyncStorage possui uma gama de comandos que permite persistir dados e consultar aqueles já gravados. A persistência funciona com a passagem de uma chave e o seu respectivo valor (ambos Strings). Veja alguns exemplos de uso desses métodos.

```JS
AsyncStorage.setItem('@chave', 'Eu gostaria de salvar isso.');
```

Salva a mensagem (segundo parâmetro) com a chave '@chave' que pode ser usada para consulta depois.

```JS
const value = await AsyncStorage.getItem('TAREFAS');
```

Consulta o valor associado a chave 'TAREFAS'.

```JS
AsyncStorage.removeItem('lista');
```

Deleta o item sob a chave 'lista' do armazenamento.

## Testes

### Preparação do ambiente
Para criação de teste unitários, testes de integração será usada a biblioteca Jest, que fornece extensivo suporte ao teste de aplicações React e React Native. Por padrão a biblioteca já vem instalada e configurada em aplicações geradas usando o comando react-native init, da react-native-cli. No entanto, para aplicações geradas e gerenciadas pelo Expo será preciso fazer alguns ajustes antes de começar com os teste realmente. O primeiro passo é instalar o Jest.

```bash
$ npm i jest-expo --save-dev
``` 

Em seguida será necessário adicionar as seguintes configurações ao arquivo **package.json**:

```JS
"scripts": {
  ...
  "test": "jest"
},
"jest": {
  "preset": "jest-expo"
}
```

Também será preciso instalar a seguinte biblioteca:

```bash
npm i react-test-renderer --save-dev
``` 

Por último, é necessário adicionar as seguintes configurações ao arquivo **package.json**:

```JS
"jest": {
  "preset": "jest-expo",
  "transformIgnorePatterns": [
    "node_modules/(?!(jest-)?react-native|react-clone-referenced-element|@react-native-community|expo(nent)?|@expo(nent)?/.*|react-navigation|@react-navigation/.*|@unimodules/.*|sentry-expo|native-base)"
  ]
}
```

### Criando testes
Agora que tudo está instalado e configurado, já é possível criar arquivos de teste. Começaremos criando testes unitários simples para o componente App, faremos isso criando um arquivo chamado App.test.js no mesmo diretório que App. Esse padrão pode ser seguido para todos os outros componentes a serem testados, NomeDoComponente.test.js, já que o Jest identificará todos esses arquivos de teste.

```JS
import React from 'react';
import renderer from 'react-test-renderer';
import App from './App';

it('App renders without crashing', () => {
const rendered = renderer.create(<App />).toJSON();
expect(rendered).toBeTruthy();
});

it('App test against snapshot', () => {
const tree = renderer.create(<App />).toJSON();
expect(tree).toMatchSnapshot();
});
```

O teste acima tenta renderizar o componente App, e se conseguir, sem quebrar, o teste passa sem erros. Para executar os testes criados, usa-se o comando abaixo:

```bash
npm test
``` 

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

```cmd
$ @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```

### Caso tenha escolhido powershell

```powershell
$ Get-ExecutionPolicy
```
Se aparecer como retorno a palavra "restricted", execute o próximo passo em seu terminal, caso não apareça, pule para o passo seguinte.

```powershell
$ Set-ExecutionPolicy AllSigned
```

Use este comando para instalar o Chocolatey:

```powershell
$ Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

Agora, verifique se o Chocolatey foi instalado com sucesso digitando no terminal:

```powershell
$ choco
```

### Instalando o Python.

```cmd
$ choco install -y Python3
```

Caso possua o Python já instalado em sua máquina, certifique-se que sua versão é superior à 2.

### Instalando o Django
Agora com o Python já instalado, vamos instalar o Django  que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

```cmd
$ pip install django
```

## Ambiente Linux
### Configurando Ambiente
Para configurar o ambiente no Linux instalaremos 2 dependências: Node e o Expo.

### Instalando o Python.

```bash
$ sudo apt install python3
```

Em seguida será necessário instalar o gerenciador de pacotes do Python, o pip, por meio do seguinte comando:

```bash
$ sudo apt install pip3
```

Caso possua o Python já instalado em sua máquina, certifique-se que sua versão é superior à 2.

### Instalando o Django
Agora com o Python já instalado, vamos instalar o Django  que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

```bash
$ pip install django
```

## Ambiente macOS
### Configurando Ambiente
Para configurar o ambiente no macOS instalaremos 2 dependências: Node e o Expo; bem como o gerenciador de pacotes Homebrew.

### Instalando Homebrew

O Homebrew é um gerenciador de pacotes para OS X muito famoso e útil. Vamos instalá-lo em nosso sistema como seguinte comando:

```bash
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Instalando o Python.

Com o Homebrew já instalados usaremos ele para instalar o Node, com o seguinte comando:

```bash
$ brew install python3
```

Caso possua o Python já instalado em sua máquina, certifique-se que sua versão é superior à 2.

### Instalando o Django
Agora com o Python já instalado, vamos instalar o Django  que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o Prompt para que o comando funcione.

```bash
$ pip install django
```

## Hello, World!
A criação de um projeto Django e execução do mesmo é feita de forma similar em todos os tipos de sistemas operacionais listados acima. 

1. No seu terminal de preferência digite o comando a seguir, ele cria um projeto Django em uma pasta com o nome especificado depois de "startproject", que também será seu apelido. 

```bash
$ django-admin startproject nome_projeto
```

2. Em seguida será necessário criar um ambiente virtual de execução da aplicação para que as dependências do projeto, e as versões do mesmo possam ser mantidas localmente para aquele projeto, ao invés de globalmente na máquina, o que poderia causar problemas no caso da execução de outros projetos com versões diferentes de dependências. Primeiro será necessário acessar a pasta do projeto. Os comandos a seguir dão conta das ativadas citadas anteriormente.

```bash
$ cd nome_projeto
$ python -m venv env
```

Uma pasta com o nome env será criada dentro da pasta do projeto. 

3. Agora será necessário ativar esse ambiente virtual, o que pode ser feito seguindo o comando abaixo de acordo com o tipo de sistema operacional:

```bash
$ env\Scripts\activate (Windows)
```

ou

```bash
$ source env/bin/activate (Linux e macOS)
```

Agora deve aparecer a marcação "(env)" no terminal antes do caminho.

4. Agora será necessário criar um arquivo com todas as dependências do projeto (até agora só o Django é necessário) e em seguida instalar essas dependências. Colocaremos apenas o nome do Django no arquivo e apenas ele será instalado, não confunda a instalação atual, no ambiente de desenvolvimento (env) com a instalação global, feita durante a preparação do ambiente. A criação do arquivo e instalação podem ser feitas da seguinte forma:

```bash
$ echo django >> requirements.txt
$ pip install -r requirements.txt
```

4. Com o Django instalado no ambiente virtual será possível iniciar o servidor Django e acessar a página inicial pelo navegador. Atenção, se o ambiente virtual estiver ativo e Django não estiver instalado no mesmo, não será possível iniciar o servidor.

```bash
$ python manage.py runserver
```

5. Com isso basta abrir o navegador e acessar localhost:8000, será aberta uma página padrão do Django informando que tudo está funcionando. 

Para parar a execução do servidor volte ao terminal e use o atalho Ctrl + C, ou feche-o. Para parar a execução do ambiente virtual feche o terminal ou use um dos comandos a seguir, de acordo com o sistema operacional:

```cmd
$ env\Scripts\deactivate (Windows)
```
ou
```bash
$ source env/bin/deactivate (Linux e macOS)
```

## Persistência.
O Django traz o SQLite como seu mecanismo de persistência de dados por padrão, portanto nenhuma instalação de Sistema de Gerenciamento de Banco de Dados é necessária, a não ser que você queria usar outro sistema. Além disso, para armazenar e recuperar as informações no banco de dados foi utilizado a API de acesso ao banco de dados automaticamente gerada do Django, os Models.

Cada model é uma classe Python que herda comportamentos da superclasse django.db.models.Model. Eles contêm atributos e comportamentos dos dados sendo armazenados. Cada model, geralmente, representa uma tabela e cada atributo, um campo da banco.

Os models podem ser editados no arquivo models.py. Abaixo está um exemplo de um model que representa um usuário. Seguido do nome de cada campo está o tipo do campo e alguns variáveis de configuração que dizem, por exemplo, se o campo pode ser vazio, nulo e o seu tamanho. A referência completa pode ser encontrada na [documentação do Django](https://docs.djangoproject.com/en/2.2/topics/db/models/).

```python
class Usuario(models.Model):
    nome = models.CharField(max_length=255, blank=False, null=False)
    cpf = models.CharField(max_length=255, blank=False, null=False)
    data_nascimento = models.CharField(max_length=255, blank=False, null=False)
    cidade_uf_nascimento = models.CharField(max_length=255, blank=False, null=False)
    email = models.CharField(max_length=255, blank=False, null=False)
    celular = models.CharField(max_length=255, blank=False, null=False)
    endereco = models.CharField(max_length=255, blank=False, null=False)

    def __str__(self):
        return self.nome
```

Para fazer as modificações no arquivo models serem refletidas no banco de dados é necessário executar o seguinte comando:

```bash
$ python manage.py migrate
```

Para criar um usuário, pode-se usar o comando a seguir:

```bash
$ Usuario.objects.create(nome = '', cpf = '', data_nascimento = '', cidade_uf_nascimento = '', email = '', celular = '', endereco = '')
```

Para consultar todos os usuários cadastrados no banco pode ser usado o seguinte comando:

```bash
$ Usuario.objects.all()
```