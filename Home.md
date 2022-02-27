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
- [10. Lista de decisões de arquitetura](#10-lista-arquitetura)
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

A definir.

# 6. Casos de Uso

A figura a seguir representa o diagrama de casos de uso do projeto:

![Use_case drawio (1)](https://user-images.githubusercontent.com/54807958/155037868-a3df4131-9484-462e-b2e7-ec2a1a9c1459.png)

# 9. Modelo de Domínio

![Modelo de Domínio drawio](https://user-images.githubusercontent.com/54807958/155862486-b4352d9b-0c00-4c9c-83f2-fbd0ff5229aa.png)
