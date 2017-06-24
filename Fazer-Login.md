# UC10 - Fazer Login

### TC01 - Verificar autenticação do administrador com dados válidos
1. Descrição: O caso de teste verifica se os dados da autenticação estão válidos.
2. Pré-Condições: Preencher todos os dados corretamente.
3. Pós-Condições: O administrador terá acesso ao sistema.
4. Dados necessários: Email e senha.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição do mapa com as funcionalidades. |
|  2 | Acessar a página de login de administrador.  |  Exibição da página de login. |
|  3 | Preencher o campo "Login". |  - |
|  4 | Preencher o campo "Senha". |  - |
|  5 | Clicar em "Login"  |  Exibição da página de cadastro de dados do site.  |

### TC02 - Verificar autenticação do administrador com dados inválidos
1. Descrição: O caso de teste verifica se os dados da autenticação foram preenchidos de forma inválida.
2. Pré-Condições: Ter algum dado preenchido de forma inválida.
3. Pós-Condições: O sistema irá apresentar uma mensagem de erro.
4. Dados necessários: Email e senha.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição do mapa com as funcionalidades. |
|  2 | Acessar a página de login de administrador.  |  Exibição da página de login. |
|  3 | Preencher o campo "Login". |  - |
|  4 | Preencher o campo "Senha". |  - |
|  5 | Clicar em "Login".  |  O login não será efetuado. Solicitação dos dados novamente.  |