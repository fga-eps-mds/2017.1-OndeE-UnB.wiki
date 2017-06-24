Neste documento identificaremos ao cliente as funcionalidades entregues, tanto de administrador quanto de visitante, explicitaremos os bugs encontrados e mostraremos as principais funcionalidades a seres desenvolvidas posteriormente.

## Principais Funcionalidades
### Visitante
#### Informações do Edifício

Ao clicar em algum edifício, aparecerá ao visitante informações como o nome, telefone, salas e uma foto de tal edifício.

[![Captura de tela de 2017-06-24 16-26-19.png](https://s23.postimg.org/kl1bejibf/Captura_de_tela_de_2017-06-24_16-26-19.png)](https://postimg.org/image/uv3qds86v/)

#### Informações das Salas

Ao clicar em alguma sala, aparecerá ao visitante informações como o nome da sala, tipo de sala e a programação por dia e horário dela.

[![Captura de tela de 2017-06-24 16-34-16.png](https://s23.postimg.org/dsigfk0az/Captura_de_tela_de_2017-06-24_16-34-16.png)](https://postimg.org/image/z262qeglj/)

#### Pesquisar

Ao clicar na barra de busca, é possível que o usuário veja tanto edifícios quanto salas com aquela palavra. Ao clicar no item desejado, aparecerá as informações do edifício e sala e a aplicação será centralizada nele.

[![Captura de tela de 2017-06-24 16-40-27.png](https://s30.postimg.org/5nrnd06pd/Captura_de_tela_de_2017-06-24_16-40-27.png)](https://postimg.org/image/gncuolx4d/)

#### Encontrar pontos

Ao clicar no segundo botão superior direito, você pode escolher o modo de visualização do mapa, habilitar/desabilitar edifícios, bicicletários, banheiros, lanchonete, ponto de acesso, ponto de ônibus e ponto de informação.

[![Captura de tela de 2017-06-24 16-49-10.png](https://s13.postimg.org/wxep05zhj/Captura_de_tela_de_2017-06-24_16-49-10.png)](https://postimg.org/image/hbxdg7nj7/)

#### Traçar Rotas

Ao clicar no terceiro botão superior esquerdo, você pode traçar rotas entre prédios e salas, e escolher no modo a pé, de bicicleta e carro. Aparecerá então o modo de viagem selecionado, a distância, o tempo para percorrer e também uma instrução passo-a-passo.

[![Captura de tela de 2017-06-24 16-52-36.png](https://s29.postimg.org/6gys6rfmv/Captura_de_tela_de_2017-06-24_16-52-36.png)](https://postimg.org/image/j8cyd9per/)

#### Tutorial

Ao clicar no quarto botão superior esquerdo, e também na primeira visita de cada usuário, aparecerá ao usuário um pequeno tutorial com as principais funcionalidades disponíveis a ele.

[![Captura de tela de 2017-06-24 16-55-37.png](https://s2.postimg.org/lpk0ply2h/Captura_de_tela_de_2017-06-24_16-55-37.png)](https://postimg.org/image/emc59zsmt/)

#### Clique com o botão direito

Ao clicar com o botão direito do mouse, o usuário poderá ter a opção de definir aquele ponto como origem ou destino para traçar rotas e ainda compartilhar sua localização, onde será copiada suas coordenadas para compartilhamento, possibilitando outro usuário encontrar aquele determinado ponto.

[![Captura de tela de 2017-06-24 16-57-47.png](https://s24.postimg.org/s2lvz228l/Captura_de_tela_de_2017-06-24_16-57-47.png)](https://postimg.org/image/qasx45ivl/)


### Administrador

A aplicação ainda conta com um painel administrativo para manipulação dos dados mostrados no mapa e para a gerência de administradores

#### Login

A página de login pode ser acessada atraves do ícone superior direito da nav bar

![icon.png](https://image.ibb.co/cyoFJQ/icon.png)

#### Autenticação

O usuário administrador pode então acessar entrar com seus dados de login

![adminLogin.png](https://preview.ibb.co/eJS9dQ/adminlogin.png)

#### Dashboard

No dashboard de administrador, é possível cadastrar, alterar e deletar edifícios, salas, pontos e plantas

![adminLogin.png](https://preview.ibb.co/nMZi55/dashboard.png)

Um exemplo do formulário de inserção de edifícios pode ser visto a seguir

![adminLogin.png](https://preview.ibb.co/hNBkJQ/buildings.png)

#### Admin

Ainda é possível gerenciar e cadastrar administradores do sistema

![admin.png](https://preview.ibb.co/ifqUdQ/admin.png)

## Bugs identificados

O maiores bugs identificados na nossa aplicação são os gerados pelas rotas. O problema era maior antes da equipe melhorar as rotas de pedestre dentro da UnB pela plataforma [OpenStreetMap](http://www.openstreetmap.org/way/332888307#map=17/-15.76342/-47.86804) . É recomendada a contínua melhora das rotas para sugestões que os pedestres da faculdade usam para possibilitar uma melhor experiência com a aplicação.

## Pontos a melhorar
Algumas futuras funcionalidades que poderão ser posteriormente adicionadas ao Onde É? Unb são as seguintes:

* Colocar imagens dos pontos de informação, como as lanchonetes, bicicletários etc.
* Colocar um sistema de usuários onde visitantes teriam suas próprias contas e poderiam contribuir para a aplicação
* Cadastro de salas por estudantes
* Opções de tutorial, responsivo de acordo com a plataforma e a própria aplicação setaria o tutorial para cada tipo de aparelho
* A criação de um framework para ser possível aumentar a abrangência da aplicação

