# UC08 - Pesquisar Locais do Campus

### TC01 - Pesquisar local com dados válidos
1. Descrição: O caso de teste verifica se a pesquisa por um local foi realizada. 
2. Pré-Condições: Preencher todos os campos.
3. Pós-Condições: O usuário poderá visualizar o local procurado.
4. Dados Necessários: Nome do local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Clicar na barra de busca.  | - |
| 3  | Inserir o nome do local. | - |
| 4  | Clicar no ícone da lupa.  | Zoom no local pesquisado. |


### TC02 - Pesquisar local com dados inválidos
1. Descrição: O caso de teste verifica se existe algum dado de preenchimento inválido.
2. Pré-Condições: Pesquisar por um local que não existe ou não está cadastrado.
3. Pós-Condições: O sistema apresentará uma mensagem de erro.
4. Dados necessários: Nome do local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Clicar na barra de busca.  | - |
| 3  | Inserir o nome do local. | - |
| 4  | Clicar no ícone da lupa.  | O local não será encontrado. |
