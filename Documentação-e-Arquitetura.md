Aqui estão listados os principais documentos de especificação do aplicativo Lontra:

# Sumário
1. [Product Backlog](https://github.com/ES2-UFPI/Lontra/wiki/Documenta%C3%A7%C3%A3o-e-Arquitetura#1-product-backlog)
2. [Especificação de Requisitos](https://github.com/ES2-UFPI/Lontra/wiki/Documenta%C3%A7%C3%A3o-e-Arquitetura#2-especifica%C3%A7%C3%A3o-de-requisitos)
3. [Arquitetura](https://github.com/ES2-UFPI/Lontra/wiki/Documenta%C3%A7%C3%A3o-e-Arquitetura#3-arquitetura)
4. [Métricas de Consulta Iteração](https://github.com/ES2-UFPI/Lontra/wiki/Documenta%C3%A7%C3%A3o-e-Arquitetura#4-m%C3%A9tricas-de-consulta)
5. [Padrões de Projeto](https://github.com/ES2-UFPI/Lontra/wiki/Documenta%C3%A7%C3%A3o-e-Arquitetura#5-padr%C3%B5es-de-projeto)
6. [Testes](https://github.com/ES2-UFPI/Lontra/wiki/Documenta%C3%A7%C3%A3o-e-Arquitetura#6-testes)

# 1. [Product Backlog](https://docs.google.com/spreadsheets/d/112a_dm20pnjzO6NPKDbnrvD9ys3UBAI_IC-ITAllaPY/edit?usp=sharing)

# 2. [Especificação de Requisitos](https://docs.google.com/document/d/1Otj2mcb4i56QBszDM-kegOF4UBNkx1PGG-H-kMbvUyA/edit?usp=sharing)

# 3. Arquitetura
## Arquitetura em Camadas

![diagrama](https://user-images.githubusercontent.com/30009999/64975297-10771380-d885-11e9-95de-42e7d08b91e0.jpeg)

### Camada de Apresentação
Interface de usuário que consome as informações disponibilizadas pela API REST e as exibe ao usuário. Nessa camada será desenvolvido uma aplicação mobile usando JavaScript, React Native e Expo.  

### Camada de Negócios
Camada que implementa uma API REST que organiza a disponibilização de dados, providos pela Camada de Dados, para a camada de apresentação e implementa as regras de negócio da aplicação para inserção, consulta e remoção de informações. Aqui será usando Python, Django, RoboBrowser, Django Rest Framework. O Django é a framework que vai prover todos os artifícios para o desenvolvimento da aplicação web, a API, incluindo disponibilização de endpoints e regras de negócio. Além disso, o Django Rest Framework é uma camada acima do Django e será responsável por prover os dados (em formato JSON) de acordo com as solicitações dos usuários (usando os métodos HTTP GET, POST, UPDATE e DELETE).

Nessa camada também será feito o scraping (ou mineração) de dados de sites de receitas. O scraping é uma técnica usada para extrair informações do código HTML de páginas na internet. Para realizar essa extração de dados também será usado Python, bem como as bibliotecas RoboBrowser e BeautifulSoup.

### Camada de Dados
Nessa camada serão armazenadas as informações dos usuários e as receitas, essas informações serão providas à Camada de Negócios que tratará de provê-los à Camada de Apresentação, assim como armazenar os dados passados pelo usuário, ou extraídos por meio de mineração, em ambos os casos respeitando regras definidas naquela camada. 
O Banco de Dados usado será o SQLite, que vem por padrão definido como Banco de Dados da Framework Django. Além disso, também será usada a API de acesso ao banco de dados automaticamente gerada do Django, o Models.

## Tecnologias
* React Native
* Expo

* Django
* RoboBrowser
* BeautifulSoup
* SQLite

## Diagrama de Classes
![Diagrama de classe UML](https://user-images.githubusercontent.com/53804505/64891916-87c06380-d649-11e9-8091-607d2792c479.png)

# 4. Métricas de Consulta 
Abaixo estão descritas as métricas de consulta utilizadas pela API que irá consultar os arquivos do banco de dados do aplicativo Lontra. As funções de consultas são implementadas com a framework Django, utilizando Querysets para filtrar e ordenar os dados extraídos do banco de dados. As três funções a seguir serão utilizadas como base para desenvolver a pesquisa inteligente com base em ingredientes:

* Receitas.objects.all();
Essa métrica vai ser utilizada para retornar todas as receitas cadastradas no banco de dados.

* Receitas.objects.filter(“____”);
Essa métrica vai ser utilizada para filtrar as receitas pelo campo especificado no programa.

* Receitas.objects.get(campo = “____”);
Essa métrica vai ser utilizada para retornar uma receita específica que será buscada com base num campo do objeto Receita fornecido pelo programa.

# 5. Padrões de Projeto
A seguir encontram-se listados os Padrões de Projeto usados no desenvolvimento do Lontra:

1. **Singleton:** O padrão de projeto especifica que apenas uma instância da classe pode existir, e esta será utilizada por toda a aplicação. Dessa forma temos apenas um ponto de acesso central a esta instância da classe. Isso pode ser visto como uma api que será responsável por intermediar as requisições do aplicativo, implementado muitas das regras da camada de negócio. No caso do Lontra o uso do padrão de projeto está centrado no arquivo Api.js. As requisições do aplicativo com a API são feitas intermediadas pelos métodos do arquivo Api.js:

* Api.js:

![image](https://user-images.githubusercontent.com/42809616/69747877-ef089280-1125-11ea-8473-03c5c20b2d6e.png)

2. **Proxy:** Padrão de projeto implementado na criação da API que provê, por meio de endpoints, as receitas, permite fazer consultas, salvar dados de consultas do usuário. A implementação citada se encaixa nesse padrão dado que o mesmo é definido pelo encapsulamento das aplicação e criação de interfaces que expõem métodos para acessar informações e serviços. No caso do Lontra o uso do padrão de projeto está centrado com a API. Com o uso de urls para o acesso das informações e serviços:

* Urls:

![image](https://user-images.githubusercontent.com/42809616/69750464-99cf7f80-112b-11ea-8341-53eddfd7b273.png)

3. **MVC:** Padrão focado no reuso de código e a separação da implementação em três camadas interconectadas, onde a apresentação dos dados e interação dos usuários (front-end) são separados dos métodos que interagem com o banco de dados (back-end). A implementação do referido padrão se deu tanto na API, através dos models, que lidam com o banco de dados, dos serializers, responsáveis por renderizar os dados para o formato json, quanto as views, que possuem as regras de negócio usadas nas consultas aos endpoints e as urls, que existem para o acesso das informações e serviços. Além disso, a visualização dos dados fica por conta da interface mobile.

* Models:

![image](https://user-images.githubusercontent.com/42809616/69748457-2d528180-1127-11ea-88fa-92eeb8963cfe.png)

* Serializers: 

![image](https://user-images.githubusercontent.com/42809616/69748607-7dc9df00-1127-11ea-97ff-f85ced659b23.png)

* Views:

![image](https://user-images.githubusercontent.com/42809616/69749267-e796b880-1128-11ea-9166-3aa7d58ccba5.png)

* Urls:

![image](https://user-images.githubusercontent.com/42809616/69750464-99cf7f80-112b-11ea-8341-53eddfd7b273.png)

# 6. Testes
* Testes do sistemas aqui: https://github.com/ES2-UFPI/Lontra/blob/master/api_lontra/lontra/tests.py
* Foram realizados os seguintes testes unitários:
1. Teste de cadastro de receita:

![image](https://user-images.githubusercontent.com/42809616/69984099-12ad4d80-1517-11ea-9ee2-cf5d8ffeeadf.png)

2. Teste de cadastro de receita invalida:

![image](https://user-images.githubusercontent.com/42809616/69984129-28bb0e00-1517-11ea-9b5a-7f0666c7fdf2.png)

3. Teste de busca por todas as receitas:

![image](https://user-images.githubusercontent.com/42809616/69983741-3328d800-1516-11ea-93a5-3d5d3ddb686a.png)

4. Teste de busca de receita por ingrediente:

![image](https://user-images.githubusercontent.com/42809616/69984160-42f4ec00-1517-11ea-83d7-c3eed4fdb9ea.png)

5. Teste de busca por receita inexistente:

![image](https://user-images.githubusercontent.com/42809616/69984200-599b4300-1517-11ea-89e4-031fd49ab63a.png)

6. Teste de verificação de endpoint:

![image](https://user-images.githubusercontent.com/42809616/69984928-fca08c80-1518-11ea-9b0b-868ca5fa1cc8.png)

7. Teste de cadastro de usuário:

![image](https://user-images.githubusercontent.com/42809616/69984988-22c62c80-1519-11ea-8398-424b9f369a98.png)

8. Teste de cadastro de categoria:

![image](https://user-images.githubusercontent.com/42809616/69985028-38d3ed00-1519-11ea-8b3c-6c3045bc2215.png)

9. Teste de cadastro de receita:

![image](https://user-images.githubusercontent.com/42809616/69985075-54d78e80-1519-11ea-8e01-7f0d69fc8038.png)

10. Teste de salvar avaliação:

![image](https://user-images.githubusercontent.com/42809616/69985242-910aef00-1519-11ea-96c6-af9cfa049219.png)