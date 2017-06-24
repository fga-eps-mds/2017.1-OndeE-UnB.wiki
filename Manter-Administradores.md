# UC11 - Manter Administradores

### TC01 - Criar um administrador com dados válidos
1. Descrição: O caso de teste verifica se os dados de cadastro preenchidos são válidos. 
2. Pré-Condição: Preencher dados corretamente.
3. Pós-Condição: Um novo administrador será salvo no banco de dados.
4. Dados necessários: Nome, email e senha.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Administradores".  | Exibição da listagem de administradores. |
| 5  | Clicar no ícone "+". | Exibição do formulário de cadastro. |
| 6  | Preencher o campo "Nome".  | - |
| 7  | Preencher o campo "Email".  | - |
| 8  | Preencher o campo "Senha".  | - |
| 9  | Preencher o campo "Confirmação de Senha".  | - |
| 10  | Clicar em "Salvar".  | O administrador é cadastrado no sistema e aparece a listagem de administradores. |

### TC02 - Criar um administrador com dados inválidos
1. Descrição: O caso de teste verifica se os dados de cadastro foram preenchidos de forma inválida. 
2. Pré-Condição: Preencher um ou mais dados de forma inválida. 
3. Pós-Condição: O sistema irá apresenta uma mensagem de erro. 
4. Dados necessários: Nome, email e senha.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Administradores".  | Exibição da listagem de administradores. |
| 5  | Clicar no ícone "+". | Exibição do formulário de cadastro. |
| 6  | Preencher o campo "Nome".  | - |
| 7  | Preencher o campo "Email".  | - |
| 8  | Preencher o campo "Senha".  | - |
| 9  | Preencher o campo "Confirmação de Senha".  | - |
| 10  | Clicar em "Salvar".  | O administrador não é cadastrado no sistema e uma mensagem informando o erro. |

### TC03 - Editar cadastro do administrador com dados válidos
1. Descrição: O caso de teste verifica se os dados alterados estão válidos.
2. Pré-Condição: Preencher os dados corretamente.
3. Pós-Condição: As alterações deverão ter sido editadas no banco de dados. 
4. Dados necessários: Nome, email e senha.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Administradores".  | Exibição da listagem de administradores. |
| 5  | Clicar no ícone de edição. | Exibição do formulário de cadastro. |
| 6  | Editar os campos desejados.  | - |
| 7  | Clicar em "Salvar".  | Os dados do administrador é editado no sistema. A página de listagem de administradores é exibida. |

### TC04 - Editar cadastro do administrador com dados inválidos
1. Descrição: O caso de teste verifica se os dados alterados foram preenchidos de forma inválida.. 
2. Pré-Condição: Preencher um ou mais dados de forma inválida.
3. Pós-Condição: O sistema deverá apresentar uma mensagem de erro.
4. Dados necessários: Nome, email e senha.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Administradores".  | Exibição da listagem de administradores. |
| 5  | Clicar no ícone de edição. | Exibição do formulário de cadastro. |
| 6  | Editar os campos desejados.  | - |
| 7  | Clicar em "Salvar".  | Os dados de administrador não é editado no sistema e uma mensagem informando o erro. |

#### TC05 - Excluir Administrador
1. Descrição: O caso de teste verifica se o administrador foi excluído do banco de dados. 
2. Pré-Condições: Estar autenticado com um administrador na aplicação.
3. Pós-Condições: O administrador será excluído do banco de dados.
4. Dados necessários: Nenhum.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Administradores".  | Exibição da listagem de administradores. |
| 5  | Clicar no ícone "X". | Mensagem de confirmação da exclusão. O administrador é retirado do sistema. |



