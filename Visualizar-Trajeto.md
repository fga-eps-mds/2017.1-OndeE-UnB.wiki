### UC07 - Visualizar Trajeto

#### TC01 - Visualizar trajeto
1. Descrição: O caso de teste verifica se a rota entre os locais é exibida.
2. Pré-Condições: Definir ponto de partida e ponto de destino.
3. Pós-Condições: A rota do trajeto deverá ser exibida.
4. Dados Necessários: Ponto de partida e ponto de destino.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Clicar no ícone de rotas.  | Exibição de coluna lateral com informações. |
| 3  | Preencher o campo "Local de Partida".  | - |
| 4  | Preencher o campo "Local de Chegada".  | - |
| 5  | Escolher o modo da rota.  | Exibição de coluna lateral com informações. |
| 6  | Clicar em "Obter Trajeto". | Exibição do caminho desejado no mapa. |

#### TC02 - Visualizar trajeto com dado inválido
1. Descrição: O caso de teste verifica se existe algum dado inválido.
2. Pré-Condições: Solicitar a rota de um local não existente no mapa.
3. Pós-Condições: O sistema deverá apresentar uma mensagem de erro.
4. Dados Necessários: Ponto de partida e ponto de destino. 

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Clicar no ícone de rotas.  | Exibição de coluna lateral com informações. |
| 3  | Preencher o campo "Local de Partida".  | - |
| 4  | Preencher o campo "Local de Chegada".  | - |
| 5  | Escolher o modo da rota.  | Exibição de coluna lateral com informações. |
| 6  | Clicar em "Obter Trajeto". | A rota não será encontrada. |