# GBG (Good Browser Games)

### Nome dos Integrantes

	
Renan Alvaro Guirado - 31906923<br>
Guilherme Henrique Battista Costa - 32051638<br>
Ricardo Nogueira Brunelli - 32016808<br>
Marcelo Hideki Ogushi Carrera - 32084201<br>

**índice**

- [1. Introdução](#1-introdução)
- [2. Escopo do projeto](#2-escopo-do-projeto)
- [3. Interessados](#3-interessados)
- [4. Objetivos funcionais](#4-objetivos-funcionais)
- [5. Objetivos não-funcionais](#5-objetivos-não-funcionais)
- [6. Casos de uso](#6-casos-de-uso)
- [7. Descrição dos casos de uso principais](#7-casos-de-uso-principais)
- [8. Protótipos de Tela](#8-protótipos-de-tela)
- [9. Modelo de domínio](#9-modelo-de-domínio)
- [10. Lista de decisões de arquitetura](#10-lista-de-decisões-de-arquitetura)
- [11. Diagrama de classes de Projeto](#11-diagrama-de-classes-de-projeto)
- [12. Diagramas de sequência de Projeto](#12-diagramas-de-sequência-de-projeto)

# 1. Introdução

Este é um documento de especificação de requisitos. Atualmente há vários jogos disponíveis na web que podem ser jogados a partir do navegador, sem a necessidade de instalar nada mais. É o que estamos chamando neste documento de browser games.

GoodBrowserGames deverá ser uma comunidade web onde seus membros poderão compartilhar as suas impressões sobre os browser gamers que já jogaram, identificando o que gostaram e o que não gostaram. Com estas informações, o GoodBrowserGames poderá dar para cada membro recomendações de browser games que ele ainda não conhece e que provavelmente irá gostar.

# 2. Escopo do projeto

O escopo deste projeto é um sistema web que permite com que membros descubram e avaliem browser games, com o intuito de criar um ambiente simples onde qualquer um possa encontrar os jogos que gosta.

# 3. Interessados

Aqueles que irão se beneficiar diretamente e aqueles que serão afetados pelo GBG:
* Administrador: Será o responsável por cadastrar e editar browser games. Poderão editar as categorias existentes de browser games ou criar uma nova. Poderão obter relatórios sobre os browser games.
* Membros: Conseguirão navegar pelo site para encontrar e avaliar browser games. Poderão escolher entre buscar um browser game por nome ou categoria.
* Visitantes: Conseguirão navegar pelo site para visualizar browser games ou se cadastrar como um membro.
* Desenvolvedores: Conseguirão, por meio do sistema de avaliação de browser games, ter uma noção se os membros estão gostando ou não dos jogos adicionados.

# 4. Objetivos Funcionais

1. O sistema deverá permitir que o administrador, e apenas ele, cadastre browser games.

2. O sistema deverá permitir que o administrador, e apenas ele, edite a lista de categorias de jogos, podendo editar categorias já existentes ou criar novas.

3. O sistema deverá permitir que qualquer pessoa possa se cadastrar como membro.

4. O sistema deverá permitir que o membro busque browser games por meio das seguintes opções:<br>
  * buscar pelo nome ou por parte do nome<br>
  * buscar pela categoria<br>

5. O sistema deverá permitir que o membro avalie um browser game e caso já o tenha avaliado, tenha a opção de editar sua avaliação.

6. O sistema deverá permitir que o membro visualize uma lista completa com as avaliações de determinado browser game.

7. O sistema deverá permitir que o membro marque uma avaliação como “útil para mim”.

8. O sistema deverá permitir que o membro visualize uma lista ordenada de browser games, de acordo com a quantidade de “útil para mim” que ele recebeu.

9. O sistema deverá fornecer recomendações de browser games para seu membro.

10. O sistema deverá permitir que o administrador obtenha de acordo com um determinado período os seguintes relatórios de operação:<br>
  * 5 jogos que receberam maior número de avaliações <br>
  * 5 membros que realizaram o maior número de avaliações <br>
  * 5 jogos que têm a maior nota média de avaliação <br>
  * 3 categorias que receberam maior número de avaliações<br>

# 5. Objetivos Não-Funcionais

a. O sistema deverá possuir uma interface simples e fácil de compreender

b. O sistema deverá ser capaz de sustentar 20 usuários simultâneos

c. O sistema deverá estar operacional por pelo menos 70% do tempo

d. O sistema deverá ser um WEB APP

e. O sistema deverá estar implementado em uma plataforma de hospedagem gratuita 

# 6. Casos de Uso

A figura a seguir representa o diagrama de casos de uso do projeto:

![Use_case drawio](https://user-images.githubusercontent.com/54807958/164504857-ab12881e-c414-4989-b22b-c1d168713561.png)

# 7. Descrição dos casos de uso principais

### 7.1. Realizar Cadastro (CDU001)

**Resumo:** Um visitante que acessa a página inicial da GBG tem a opção de tornar-se um membro. Tornando-se um membro, ele poderá avaliar e obter recomendações de browser games.<br>
**Ator principal:** Visitante<br>
**Pré-condições:** Nenhuma<br>
**Pós-condições:** O visitante está registrado como membro e consegue acessar as funções restritas aos membros da GBG.<br>

#### Fluxo principal
1. O visitante seleciona a opção de tornar-se um membro.
2. O sistema solicita os dados iniciais para o registro: nome completo, username, senha, data de nascimento, estado e país.
3. O visitante fornece os dados solicitados.
4. O sistema verifica se o username informado está disponível.
5. O sistema verifica se a senha do visitante atende os critérios estabelecidos
6. O sistema registra o visitante como membro.
7. O sistema informa o visitante de que ele está registrado e pode acessar o sistema.

### Fluxos de exceção
#### Passo 4 (username não está disponível):
* O sistema verifica que o username escolhido já está sendo utilizado e solicita que o visitante escolha outro. O caso de uso retorna para o passo 2 do fluxo principal.
#### Passo 5 (senha não tem o mínimo de 6 caracteres):
* O sistema verifica que a senha escolhida não atende os critérios apresentados e solicita que o visitante escolha outra senha. O caso de uso retorna para o passo 2 do fluxo principal.

### 7.2. Avaliar Browser Games (CDU002)
**Resumo:** O membro irá realizar a avaliação de um browser game que ele já jogou.<br>
**Ator principal:** Membro<br>
**Pré-condições:** O usuário é um membro registrado da GBG e já havia pesquisado um determinado Browser Game<br>
**Pós-condições:** A avaliação é registrada no sistema.<br>
#### Fluxo principal
1. O membro seleciona a opção de avaliar um browser game.
2. O sistema solicita ao membro uma avaliação de 1 a 5 estrelas e um breve comentário sobre o browser game.
3. O membro fornece a avaliação, o comentário e clica em confirmar.
4. O sistema apresenta a avaliação para o cliente e pede uma última confirmação.
5. O membro confirma que está de acordo com a avaliação que ele escreveu.
6. O sistema cria e registra a avaliação de determinado browser game.
### Fluxos de exceção
#### Passo 5 (o cliente não confirma sua avaliação):
* O caso de uso retorna para o passo 3 do fluxo principal.

### 7.3. Buscar Browser Games (CDU003)
**Resumo:** O membro irá realizar a busca de um browser game<br>
**Ator principal:** Membro<br>
**Pré-condições:** O usuário é um membro registrado da GBG <br>
**Pós-condições:** Um browser game será devolvido ao membro.<br>
#### Fluxo principal
1. O membro seleciona a opção de buscar um browser game.
2. O sistema fornece ao membro as opções para buscar um game.
3. O membro seleciona a opção de busca pelo nome.
4. O sistema solicita o nome do game que o membro deseja buscar.
5. O membro fornece o nome do game.
6. O sistema devolve ao membro o browser game na qual ele estava buscando.
### Fluxo alternativo 1
3.1 O membro seleciona a opção de busca pela categoria.<br>
3.2 O sistema fornece ao membro uma lista das categorias cadastradas.<br>
3.3 O membro seleciona uma das categorias.<br>
3.4 O sistema apresenta uma lista dos browser games da categoria escolhida em ordem alfabética.<br>
### Fluxos de exceção
#### Passo 6 (nome inválido):
* O sistema verifica que não existe um browser game com aquele determinado nome e informa ao membro. O caso de uso retorna para o passo 3 do fluxo principal.

### 7.4. Cadastrar Browser Games (CDU004)
**Resumo:** O administrador cadastra um novo browser game no sistema.<br>
**Ator principal:** Administrador<br>
**Pré-condições:** Nenhuma<br>
**Pós-condições:** Um novo Browser é adicionado ao sistema.<br>
#### Fluxo principal
1. O administrador seleciona a opção de cadastrar um browser gane.
2. O sistema carrega a tela de cadastro de browser game.
3. O administrador fornece ao sistema o nome, categoria, URL de acesso ao jogo, URL do vídeo de demonstração, descrição e imagem ilustrativa.
4. O sistema valida as informações e cadastra o novo browser game.
5. O sistema informa que o game foi cadatrado com sucesso.
6. O sistema retornar ao menu de administrador.

### Fluxos de exceção
#### Passo 4 (informações inválidas):
* O caso de uso retorna para o passo 3 do fluxo principal.

### 7.5. Atualizar Cadastro (CDU005)
**Resumo:** Um membro clica no menu do site e escolhe a opção de atualizar cadastro.<br>
**Ator principal:** Membro<br>
**Pré-condições:** Nenhuma<br>
**Pós-condições:** O Membro tem seu cadastro atualizado.<br>
#### Fluxo principal
1. O membro seleciona a opção de atualizar cadastro no menu do site.
2. O sistema carrega a tela de atualização de cadastro.
3. O membro fornece os novos dados que serão utilizados e pressiona o botão atualizar.
4. O sistema verifica se os novos dados inseridos são válidos.
5. O sistema atualiza os dados do membro em questão
### Fluxos de exceção
#### Passo 4 (dados inválidos):
* O caso de uso retorna para o passo 3 do fluxo principal.

# 8. Protótipos de Tela

### Home/Recomendações
![Home](https://user-images.githubusercontent.com/54807958/156898104-9a6d6bc9-bf13-42ea-9dc2-7cad3fb3bbbb.png)

### Login
![Login](https://user-images.githubusercontent.com/54807958/156898131-f76f31ed-1f73-40ff-ada8-8baed392cd71.png)

### Cadastro
![Cadastro](https://user-images.githubusercontent.com/54807958/156898134-0ea06bff-3614-4e24-b542-ba8132c43afb.png)

### Admin Menu
![Admin Menu](https://user-images.githubusercontent.com/54807958/156898144-e9714186-0a95-4fb0-96d9-166c15e144a9.png)

### Admin Cadastro
![Admin Cadastro](https://user-images.githubusercontent.com/54807958/156898143-b996aadd-ec7b-47d1-a1df-fc810786c19f.png)

### Avaliações
![Avaliações](https://user-images.githubusercontent.com/54807958/156898152-7bc23558-4ad3-403f-8e22-64e6dbcb2486.png)

### Avaliar
![Avaliar](https://user-images.githubusercontent.com/54807958/156898154-3fec07b0-19f7-47c9-8497-4715bea386a6.png)

### Link do protótipo: [Protótipo GBG](https://www.figma.com/file/yQTelSD9jasGwBu46vdPyl/GBG_PROTOTIPO?node-id=0%3A1)

# 9. Modelo de Domínio

![Modelo de Domínio drawio](https://user-images.githubusercontent.com/54807958/164547788-f9a71e19-3ca6-4056-93cd-725af4ca9064.png)

# 10. Lista de decisões de arquitetura

### Front-end
#### Justificativa: os 3 elementos a seguir são extremamente bem difundidos no atual mercado tecnológico e sua utilização e conhecida por todos os integrantes do grupo.
* HTML
* CSS
* JavaScript

### Back-end
#### Justificativa: O Python é a linguagem de programação na qual o grupo possui mais conhecimento e seu framework Django, que vem cresecendo muito nos últimos anos, nos fornecerá a capacidade de utiliza-la para gerir um web app.
* Python
* Framework Django - Padrão de projeto MVT (Model, View, Template)

### Base de Dados
#### Justificativa: O PostgreSQL é uma das base de dados que já vem integrada com serviço de hospedagem heroku, então a sua implantação será mais simples e efetiva.
* PostgreSQL

### Hospedagem do Web APP
#### **Justificativa:** O Heroku é uma ferramenta de hospedagem gratuita que já foi utilizada por alguns integrantes do grupo, porém tudo está suscetível a mudanças nesse aspecto.
* Heroku

# 11. Diagrama de classes de Projeto

![Diag_classes_2 0](https://user-images.githubusercontent.com/54807958/164550855-b6e73bc0-7c6c-400e-863f-229558a4a950.png)

# 12. Diagramas de sequência de Projeto

## 12.1. Realizar Cadastro (CDU001)
![Diag_Seq_cadastrarMembro](https://user-images.githubusercontent.com/54807958/156276610-0498eab0-9058-41f9-87ae-88ba4a7b5732.png)

## 12.2. Avaliar Browser Games (CDU002)
![Diag_Seq_aval](https://user-images.githubusercontent.com/54807958/156276563-a4b55e56-a879-42a6-97cc-52de9de2f8ab.png)

## 12.3. Buscar Browser Games (CDU003)
![Diag_Seq_busca](https://user-images.githubusercontent.com/54807958/156276627-3445e1e1-0633-4340-9d62-0142a98fead0.png)

## 12.4. Cadastrar Browser Games (CDU004)
![Diag_Seq_cadastrarGame](https://user-images.githubusercontent.com/54807958/156276636-ccf616b9-b66b-4b2b-a88d-157c2a788f61.png)

## 12.5. Atualizar Cadastro (CDU005)
![Diag_Seq_atualizarCadastro](https://user-images.githubusercontent.com/54807958/156900803-e2691f54-6ce3-453a-b5e5-1d4f5ca9c4a7.png)

