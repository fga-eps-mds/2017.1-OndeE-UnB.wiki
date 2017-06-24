# UC05 - Manter Pontos de Acesso

### TC01 - Criar Ponto de Acesso com dados válidos
1. Descrição: O caso de teste verifica se os dados do registro estão válidos.
2. Pré-Condições: Estar autenticado como administrador na aplicação e ter todos os dados preenchidos corretamente.
3. Pós-Condições: Um novo ponto de acesso é cadastrado no banco de dados.
4. Dados Necessários: Nome e Local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Pontos".  | Exibição da listagem de pontos. |
| 5  | Clicar no ícone "+". | Exibição do formulário de cadastro. |
| 6  | Preencher o campo "Título".  | - |
| 7  | Preencher o campo "Tipo de ponto".  | - |
| 8  | Preencher o campo "Descrição".  | - |
| 9  | Marcar o ponto no mapa.  | - |
| 11  | Clicar em "Salvar".  | O ponto de acesso é cadastrado no sistema e aparece a listagem de pontos. |

### TC02 - Criar ponto de acesso com dados inválidos ou em branco
1. Descrição: O caso de teste verifica se algum dado de registro está preenchido de forma incorreta ou em branco.
2. Pré-Condições: Estar autenticado como administrador na aplicação e ter algum dado preenchido de forma incorreta ou em branco.
3. Pós-Condições: O sistema apresenta mensagem de erro e retorna para cadastro.
4. Dados Necessários: Nome e Local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Pontos".  | Exibição da listagem de pontos. |
| 5  | Clicar no ícone "+". | Exibição do formulário de cadastro. |
| 6  | Preencher o campo "Título".  | - |
| 7  | Preencher o campo "Tipo de ponto".  | - |
| 8  | Preencher o campo "Descrição".  | - |
| 9  | Marcar o ponto no mapa.  | - |
| 11  | Clicar em "Salvar".  | O ponto de acesso não é cadastrado no sistema e uma mensagem informando o erro. |


### TC03 - Editar Ponto de Acesso com dados válidos
1. Descrição: O caso de teste verifica se os dados alterados estão válidos.
2. Pré-Condições: Estar autenticado como administrador na aplicação e ter todos os dados preenchidos corretamente.
3. Pós-Condições: As informações deverão ter sido editadas no banco de dados. 
4. Dados Necessários: Nome e Local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Pontos".  | Exibição da listagem de pontos. |
| 5  | Clicar no ícone de edição. | Exibição do formulário de cadastro. |
| 6  | Editar os campos desejados.  | - |
| 7  | Clicar em "Salvar".  | Os dados do ponto de acesso são editado no sistema. A página de listagem de pontos é exibida. |

### TC04 - Editar ponto de acesso com dados inválidos ou em branco
1. Descrição: O caso de teste verifica se os dados alterados estão preenchidos de forma incorreta ou em branco.
2. Pré-Condições: Estar autenticado como administrador na aplicação e ter algum dado preenchido de forma incorreta ou em branco.
3. Pós-Condições: O sistema apresenta mensagem de erro e retorna para o cadastro.
4. Dados Necessários: Nome e Local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Pontos".  | Exibição da listagem de pontos. |
| 5  | Clicar no ícone de edição. | Exibição do formulário de cadastro. |
| 6  | Editar os campos desejados.  | - |
| 7  | Clicar em "Salvar".  | Os pontos de acesso não são editados no sistema e uma mensagem informando o erro. |

#### TC05 - Excluir Ponto de Acesso
1. Descrição: O caso de teste verifica se o ponto de acesso foi excluído do mapa.
2. Pré-Condições: Estar autenticado como administrador na aplicação.
3. Pós-Condições: O ponto de acesso deverá ter sido excluído do mapa.
4. Dados Necessários: Nenhum. 

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Pontos".  | Exibição da listagem de pontos. |
| 5  | Clicar no ícone "X". | Mensagem de confirmação da exclusão. O ponto de acesso é retirado do sistema. |