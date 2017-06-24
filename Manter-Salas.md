# UC03 - Manter Salas

### TC01 - Criar Sala com dados válidos
1. Descrição: O caso de teste verifica se os dados do registro estão válidos.
2. Pré-Condições: Estar autenticado como administrador na aplicação e ter todos os dados preenchidos corretamente.
3. Pós-Condições: Uma nova sala é cadastrada no banco de dados.
4. Dados Necessários: Turma, Tipo de Sala, Matérias, Nome do professor, Dias e horas de aula, Edifício, Nome, Local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Salas".  | Exibição da listagem de salas. |
| 5  | Clicar no ícone "+". | Exibição do formulário de cadastro. |
| 6  | Preencher o campo "Acrônimo".  | - |
| 7  | Preencher o campo "Título".  | - |
| 8  | Preencher o campo "Edifício".  | - |
| 9  | Preencher o campo "Tipo de Sala".  | - |
| 10  | Desenhar a sala no mapa.  | - |
| 11  | Clicar em "Salvar".  | A sala é cadastrada no sistema e aparece a listagem de salas. |

### TC02 - Criar sala com dados inválidos ou em branco
1. Descrição: O caso de teste verifica se algum dado de registro está preenchido de forma incorreta ou em branco.
2. Pré-Condições: Estar autenticado como administrador na aplicação e ter algum dado preenchido de forma incorreta ou em branco.
3. Pós-Condições: O sistema apresenta mensagem de erro e retorna para cadastro.
4. Dados Necessários: Turma, Tipo de Sala, Matérias, Nome do professor, Dias e horas de aula, Edifício, Nome, Local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Salas".  | Exibição da listagem de salas. |
| 5  | Clicar no ícone "+". | Exibição do formulário de cadastro. |
| 6  | Preencher o campo "Acrônimo".  | - |
| 7  | Preencher o campo "Título".  | - |
| 8  | Preencher o campo "Edifício".  | - |
| 9  | Preencher o campo "Tipo de Sala".  | - |
| 10  | Desenhar a sala no mapa.  | - |
| 11  | Clicar em "Salvar".  | A sala não é cadastrada no sistema e uma mensagem informando o erro. |

### TC03 - Editar Sala com dados válidos
1. Descrição: O caso de teste verifica se os dados alterados estão válidos.
2. Pré-Condições: Estar autenticado como administrador na aplicação e ter todos os dados preenchidos corretamente.
3. Pós-Condições: As informações deverão ter sido editadas no banco de dados.  
4. Dados Necessários: Turma, Tipo de Sala, Matérias, Nome do professor, Dias e horas de aula, Edifício, Nome, Local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Salas".  | Exibição da listagem de salas. |
| 5  | Clicar no ícone de edição. | Exibição do formulário de cadastro. |
| 6  | Editar os campos desejados.  | - |
| 7  | Clicar em "Salvar".  | Os dados da sala é editada no sistema. A página de listagem de salas é exibida. |

### TC04 - Editar sala com dados inválidos ou em branco
1. Descrição: O caso de teste verifica se os dados alterados estão preenchidos de forma incorreta ou em branco.
2. Pré-Condições: Estar autenticado como administrador na aplicação e ter algum dado preenchido de forma incorreta ou em branco.
3. Pós-Condições: O sistema apresenta mensagem de erro e retorna para o cadastro.
4. Dados Necessários: Turma, Tipo de Sala, Matérias, Nome do professor, Dias e horas de aula, Edifício, Nome, Local.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Salas".  | Exibição da listagem de salas. |
| 5  | Clicar no ícone de edição. | Exibição do formulário de cadastro. |
| 6  | Editar os campos desejados.  | - |
| 7  | Clicar em "Salvar".  | Os dados da sala não são cadastrados no sistema e uma mensagem informando o erro. |

#### TC05 - Excluir Sala
1. Descrição: O caso de teste verifica se a sala foi excluído do mapa.
2. Pré-Condições: Estar autenticado como administrador na aplicação.
3. Pós-Condições: A sala deverá ter sido excluída do mapa.
4. Dados Necessários: Nenhum.

| Passo  | Ações  |  Resultados Esperados |
|---|:---:|---|
|  1 | Acessar a página inicial do site.  |  Exibição da página inicial. |
| 2  | Acessar a página de login de administrador.  |  Exibição da página de login. |
| 3  | Inserir o cadastro de administrador.  | Exibição da página de cadastro de dados do site. |
| 4  | Clicar em "Salas".  | Exibição da listagem de Salas. |
| 5  | Clicar no ícone "X". | Mensagem de confirmação da exclusão. A sala é retirado do sistema. |
