# 1. Casos de Teste

## 1.1 Adicionar Aluno


![FluxoAdicionarAluno-Page-1 drawio](https://user-images.githubusercontent.com/69877795/172074181-7ffcb28a-1a63-44ab-83eb-095623796c02.png)

|                                         |                 |                       |
| --------------------------------------- | --------------- | --------------------- |
| Tabela de cenários : E1 Adicionar Aluno |                 |                       |
| Cenário 1                               | Fluxo Principal |                       |
| Cenário 2                               | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 3                               | Fluxo Principal | Fluxo Alternativo 6.b |

| Cenários                   |                1                       |             2                       |       3                                           |
| ------------------ | ------------------------------------- | ----------------------------------- | ------------------------------------------------ |
| CPF                | válido                                | inválido                            | não informado                                    |
| e-mail             | válido                                | válido                              | não informado                                    |
| Data de nascimento | válido                                | válido                              | válido                                           |
| RG                 | válido                                | inválido                            | não informado                                    |
| Órgão expedidor    | válido                                | válido                              | não informado                                    |
| Telefone 1         | válido                                | qualquer                            | não informado                                    |
| Telefone 2         | válido                                | qualquer                            | não informado                                    |
| Botão Acionado     | Cadastrar                             | Cadastrar                           | Cadastrar                                        |
| Pós-condição       | O Sistema emite a carteira de filiado | Erro: dados inválidos, volta início | Erro: dados obrigatórios em branco, volta início |

<html>
<body>
<!--StartFragment-->

Pre-condições / Suposições | 1- O secretário está com o sistema iniciado na tela principal.;  2- A taxa de filiação já foi paga;
-- | --


<!--EndFragment-->
</body>
</html>

### **Roteiro Cenário 1**

1.  Estando na tela inicial, selecionar a opção “Cadastrar Aluno” no
    sistema.

2.  Digitar os dados para cadastro do aluno:
    
    1.  > nome: Luis Assis
    
    2.  > CBJ: 5362
    
    3.  > CPF: 123.123.431-2
    
    4.  > e-mail: luisAssis01@gmail.com
    
    5.  > data de nascimento: 11/02/2010 (calendário do sistema)
    
    6.  > RG: 91.234.567-8
    
    7.  > Órgão expedidor: SSP
    
    8.  > telefone 1: 1324-5677
    
    9.  > telefone 2: 9876-1234

3.  Confirmar o cadastro clicando no botão “Cadastrar”.

4.  Verificar se o Sistema está validando corretamente os dados.

5.  Verificar se o cadastro foi concluído.

6.  Verificar se o Sistema emite a carteira de filiado.

### **Roteiro Cenário 2**

1.  Estando na tela inicial, selecionar a opção “Cadastrar Aluno” no
    sistema.

2.  Digitar os dados para cadastro do aluno:
    
    1.  > nome: Luis Assis
    
    2.  > CBJ: 5362
    
    3.  > CPF: 12312342
    
    4.  > e-mail: luisAssis01@gmail.com
    
    5.  > data de nascimento: 11/02/2010 (calendário do sistema)
    
    6.  > RG: 91234
    
    7.  > Órgão expedidor: SSP
    
    8.  > telefone 1: 1324-5677
    
    9.  > telefone 2: 9876-1234

3.  Confirmar o cadastro clicando no botão “Cadastrar”.

4.  Verificar se o Sistema está validando corretamente os dados.

5.  Sistema retorna mensagem informando para corrigir os dados
    inválidos.

### **Roteiro Cenário 3**

1.  Estando na tela inicial, selecionar a opção “Cadastrar Aluno” no
    sistema.

2.  Digitar os dados para cadastro do aluno:
    
    1.  > nome: Luis Assis
    
    2.  > CBJ: 5362
    
    3.  > CPF ( manter em branco): ””
    
    4.  > e-mail ( manter em branco): ””
    
    5.  > data de nascimento: 11/02/2010 (calendário do sistema)
    
    6.  > RG ( manter em branco): ””
    
    7.  > Órgão expedidor ( manter em branco): ””
    
    8.  > telefone 1 ( manter em branco): ””
    
    9.  > telefone 2 ( manter em branco): ””

3.  Confirmar o cadastro clicando no botão “Cadastrar”.

4.  Verificar se o Sistema está validando corretamente os dados.

5.  Sistema retorna mensagem informando para preencher os dados
    obrigatórios que estão em branco.

## 1.2 Buscar Aluno

![fluxoBuscarAluno-Page-1 drawio](https://user-images.githubusercontent.com/69877795/172074145-5a3e5b0f-6f03-4ae3-8f0b-73a035274e28.png)


|                                      |                 |                       |
| ------------------------------------ | --------------- | --------------------- |
| Tabela de cenários : E2 Buscar Aluno |                 |                       |
| Cenário 1                            | Fluxo Principal |                       |
| Cenário 2                            | Fluxo Principal | Fluxo Alternativo 4.a |

|        cenários       |                  1                             |                    2                             |
| ------------ | --------------------------------------------- | ----------------------------------------------- |
| Botão        | Buscar                                        | Buscar                                          |
| Pós-condição | Sistema encontra e retorna  registro do aluno | Sistema envia mensagem de Aluno não encontrado. |

<html>
<body>
<!--StartFragment-->

Pre-condições / Suposições | 1- Já existem alunos cadastrados no sistema.; 2- O secretário já sabe qual aluno vai buscar e algumas dados sobre ele.; 3- O secretário está com o sistema iniciado na tela principal.
-- | --


<!--EndFragment-->
</body>
</html>

### **Roteiro Cenário 1**

Pré-condição: O aluno Luis Assis já deve estar cadastrado no sistema.

1.  Estando na tela inicial, selecionar a opção “Buscar Aluno” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do Aluno
    para busca:
    
    1.  > Registro FPIJ ( manter em branco): ””
    
    2.  > nome: Luis Assis

> 

3.  Confirmar o cadastro clicando no botão “Buscar”.
4.  Verificar se o Sistema retornou o aluno com o nome informado (Luis
    Assis).

### **Roteiro Cenário 2**

1.  Estando na tela inicial, selecionar a opção “Buscar Aluno” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do Aluno
    para busca:
    
    1.  > Registro FPIJ ( manter em branco): ””
    
    2.  > nome: José Roberto

> 

3.  Confirmar o cadastro clicando no botão “Buscar”.
4.  O sistema deve informar que o Aluno não foi encontrado.


## 1.3 Atualizar Aluno

![Untitled Diagram-Page-1 drawio](https://user-images.githubusercontent.com/69877795/172074027-4997b854-0597-4612-b4e4-ad9deabb5fe8.png)

|                                         |                 |                       |
| --------------------------------------- | --------------- | --------------------- |
| Tabela de cenários : E3 Atualizar Aluno |                 |                       |
| Cenário 1                               | Fluxo Principal |                       |
| Cenário 2                               | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3                               | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4                               | Fluxo Principal | Fluxo Alternativo 6.b |

|         cenários             |                        1        |                   2             |                3                     |        4                                                     |
| ------------------- | ------------------------------ | ------------------------------ | ----------------------------------- | ----------------------------------------------------------- |
| Informação Alterada | válido                         | qualquer                       | não informado                       | inválida                                                    |
| Botão Buscar        | não pressionado                | pressionado                    | não pressionado                     | não pressionado                                             |
| Botão Alterar       | pressionado                    | pressionado                    | pressionado                         | pressionado                                                 |
| Pós-condição        | Altera as informações do Aluno | Altera as informações do Aluno | Erro: dados inválidos, volta início | Erro: dados obrigatórios não foram fornecidos, volta início |

<html>
<body>
<!--StartFragment-->

Pre-condições / Suposições | 1- O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema; 2- O secretário está com o sistema iniciado na tela principal
-- | --


<!--EndFragment-->
</body>
</html>

### **Roteiro Cenário 1**
**Pré-condição: Aluno com registro FPIJ: 1 cadastrado

1.  Estando na tela inicial, selecionar a opção “Atualizar Aluno” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do Aluno
    para busca:
    
    1.  > Registro FPIJ: 1
    
    2.  > nome (manter em branco): ""

> 

3.  Confirmar o cadastro clicando no botão “Buscar”.
4.  O sistema encontra o Aluno e retorna as informações na página "Atualizar Aluno".
5.  Alterar o telefone 1 do Aluno com Registro 1 para "4440-6543".
6.  Confirmar atualização dos dados clicando no botão "Atualizar".
7.  Sistema deve atualizar as informações do Aluno.

### **Roteiro Cenário 2**
**Pré-condição: Aluno com nome José Oliveira cadastrado no sistema

1.  Estando na tela inicial, selecionar a opção “Atualizar Aluno” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do Aluno
    para busca:
    
    1.  > Registro FPIJ ( manter em branco): ""
    
    2.  > nome : José Oliveira

> 

3.  Confirmar o cadastro clicando no botão “Buscar”.
4.  O sistema encontra o Aluno e retorna as informações na página "Atualizar Aluno".
5.  Alterar o telefone 1 do Aluno com Registro 1 para "4422-6540".
6.  Confirmar atualização dos dados clicando no botão "Atualizar".
7.  Sistema deve atualizar as informações do Aluno.

### **Roteiro Cenário 3**
**Pré-condição: Aluno com nome José Oliveira cadastrado no sistema

1.  Estando na tela inicial, selecionar a opção “Atualizar Aluno” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do Aluno
    para busca:
    
    1.  > Registro FPIJ ( manter em branco): ""
    
    2.  > nome : José Oliveira

> 

3.  Confirmar o cadastro clicando no botão “Buscar”.
4.  O sistema encontra o Aluno e retorna as informações na página "Atualizar Aluno".
5.  Alterar o CPF do Aluno para "1234".
6.  Confirmar atualização dos dados clicando no botão "Atualizar".
7.  Sistema deve dar erro de "dados inválidos" retornando ao início.

### **Roteiro Cenário 4**
**Pré-condição: Aluno com registro FPIJ: 1 cadastrado

1.  Estando na tela inicial, selecionar a opção “Atualizar Aluno” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do Aluno
    para busca:
    
    1.  > Registro FPIJ: 1
    
    2.  > nome (manter em branco): ""

> 

3.  Confirmar o cadastro clicando no botão “Buscar”.
4.  O sistema encontra o Aluno e retorna as informações na página "Atualizar Aluno".
5.  Alterar o telefone 1 do Aluno com Registro 1 para "".
6.  Confirmar atualização dos dados clicando no botão "Atualizar".
7.  Sistema deve retornar erro solicitando o preenchimento dos Dados obrigatórios.

## 1.4 Buscar Professor

![fluxoBuscarAluno-Page-1 drawio](https://user-images.githubusercontent.com/69877795/172074145-5a3e5b0f-6f03-4ae3-8f0b-73a035274e28.png)

|                                          |                 |                       |
| ---------------------------------------- | --------------- | --------------------- |
| Tabela de cenários : E5 Buscar Professor |                 |                       |
| Cenário 1                                | Fluxo Principal |                       |
| Cenário 2                                | Fluxo Principal | Fluxo Alternativo 4.a |

|      cenários         |                         1                         |                      2                               |
| ------------ | ------------------------------------------------ | --------------------------------------------------- |
| Botão        | Buscar                                           | Buscar                                              |
| Pós-condição | Sistema encontra e retorna registro do professor | Sistema envia mensagem de Professor não encontrado. |

<html>
<body>
<!--StartFragment-->

Pre-condições / Suposições | 1- Já existem professores cadastrados no sistema; 2- O secretário já sabe qual professor vai buscar e algumas dados sobre ele; 3- O secretário está com o sistema iniciado na tela principal.
-- | --


<!--EndFragment-->
</body>
</html>

### **Roteiro Cenário 1**

Pré-condição: O professor “Thiago Alcântara” já deve estar cadastrado no
sistema.

1.  Estando na tela inicial, selecionar a opção “Buscar Professor” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do
    Professor para busca:
    
    1.  > Registro FPIJ ( manter em branco): ””
    
    2.  > nome: Thiago Alcântara

> 

1.  Confirmar o cadastro clicando no botão “Buscar”.
2.  Verificar se o Sistema retornou os registros do professor com o nome
    informado (Thiago Alcântara).

### **Roteiro Cenário 2**

1.  Estando na tela inicial, selecione a opção “Buscar Professor” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do
    Professor para busca:
    
    1.  > Registro FPIJ ( manter em branco): ””
    
    2.  > nome: Manuela Silva

> 

1.  Confirmar o cadastro clicando no botão “Buscar”.
2.  O sistema deve informar que o professor não foi encontrado.

## 1.6 Adicionar Entidade

![addEntidade-Page-1 drawio](https://user-images.githubusercontent.com/69877795/172078467-66b5eb9c-0b20-4257-a0ea-bf448ef22a87.png)

|                                            |                 |                       |
| ------------------------------------------ | --------------- | --------------------- |
| Tabela de cenários : E7 Adicionar Entidade |                 |                       |
| Cenário 1                                  | Fluxo Principal |                       |
| Cenário 2                                  | Fluxo Principal | Fluxo Alternativo 5.a |
| Cenário 3                                  | Fluxo Principal | Fluxo Alternativo 6.b |

|     cenários            |                 1                          |                 2                    |               3                                   |
| -------------- | ----------------------------------------- | ----------------------------------- | ------------------------------------------------ |
| Entidade       | válido                                    | válido                              | não informado                                    |
| Cnpj           | válido                                    | inválido                            | não informado                                    |
| Telefone 1     | válido                                    | inválido                            | não informado                                    |
| Telefone 2     | válido                                    | inválido                            | não informado                                    |
| Botão Acionado | Cadastrar                                 | Cadastrar                           | Cadastrar                                        |
| Pós-condição   | O Sistema confirma o cadastro da entidade | Erro: dados inválidos, volta início | Erro: dados obrigatórios em branco, volta início |

<html>
<body>
<!--StartFragment-->

Pre-condições / Suposições | 1. O secretário está com o sistema iniciado na tela principal.
-- | --


<!--EndFragment-->
</body>
</html>

### **Roteiro Cenário 1**

1.  Estando na tela inicial, selecione a opção “Cadastrar Entidade” no
    sistema.

2.  Digitar os dados para cadastro do aluno:
    
    1.  > entidade: Academia RedShark
    
    2.  > CNPJ: 44.776.658/0001-65
    
    3.  > Telefone 1: 4722-8966
    
    4.  > Telefone 2: 8762-0021

> 

1.  Confirmar o cadastro clicando no botão “Cadastrar”.
2.  Verificar se o Sistema está validando corretamente os dados.
3.  Verificar se o cadastro foi concluído.
4.  Sistema confirma o cadastro enviando uma mensagem.

### **Roteiro Cenário 2**

1.  Estando na tela inicial, selecionar a opção “Cadastrar Aluno” no
    sistema.

2.  Digitar os dados para cadastro do aluno:
    
    1.  > entidade: Academia RedShark
    
    2.  > CNPJ: banana
    
    3.  > Telefone 1: 4722-8966
    
    4.  > Telefone 2: 8762-0021

3.  Confirmar o cadastro clicando no botão “Cadastrar”.

4.  Verificar se o Sistema está validando corretamente os dados.

5.  Sistema retorna mensagem informando para corrigir os dados
    inválidos(CNPJ: banana).

### **Roteiro Cenário 3**

1.  Estando na tela inicial, selecionar a opção “Cadastrar Aluno” no
    sistema.

2.  Digitar os dados para cadastro do aluno:
    
    1.  > entidade (manter em branco): “”
    
    2.  > CNPJ (manter em branco): “”
    
    3.  > Telefone 1 (manter em branco): “”
    
    4.  > Telefone 2 (manter em branco): “”

3.  Confirmar o cadastro clicando no botão “Cadastrar”.

4.  Verificar se o Sistema está validando corretamente os dados.

5.  Sistema retorna mensagem informando para preencher os dados
    obrigatórios que estão em branco.

## 1.6 Buscar Entidade

![fluxoBuscarAluno-Page-1 drawio](https://user-images.githubusercontent.com/69877795/172074145-5a3e5b0f-6f03-4ae3-8f0b-73a035274e28.png)

|                                         |                 |                       |
| --------------------------------------- | --------------- | --------------------- |
| Tabela de cenários : E8 Buscar Entidade |                 |                       |
| Cenário 1                               | Fluxo Principal |                       |
| Cenário 2                               | Fluxo Principal | Fluxo Alternativo 4.a |

|      cenários         |                   1                    |                              2                      |
| ------------ | ------------------------------------- | -------------------------------------------------- |
| Botão        | Buscar                                | Buscar                                             |
| Pós-condição | Sistema retorna a entidade encontrada | Sistema envia mensagem de Entidade não encontrada. |

<html>
<body>
<!--StartFragment-->

Pre-condições / Suposições | 1- Já existem entidades cadastradas no sistema; 2- O secretário já sabe qual entidade vai buscar e algumas dados sobre ela;  
 3- O secretário está com o sistema iniciado na tela principal.
-- | --


<!--EndFragment-->
</body>
</html>

### **Roteiro Cenário 1**

Pré-condição: A entidade “Academia RedShark” já deve estar cadastrada no
sistema.

1.  Estando na tela inicial, selecionar a opção “Buscar Aluno” no
    sistema.
2.  Após a abertura da página de cadastro preencher os dados do Aluno
    para busca:

    1.  > nome: Academia RedShark
> 

3.  Confirmar o cadastro clicando no botão “Buscar”.
4.  Verificar se o Sistema conseguiu encontrar e retornar as informaçoes
    da entidade “Academia RedShark”.

### **Roteiro Cenário 2**

1.  Estando na tela inicial, selecionar a opção “Buscar Aluno” no
    sistema.
2.  Após a abertura da página de cadastro preencher o nome da Entidade
    para busca:

    1.  > entidade (manter em branco): Academia BlueFitness
> 

3.  Confirmar o cadastro clicando no botão “Buscar”.
4.  Sistema deve retornar mensagem informando não ter encontrado a
    entidade com o nome “Academia BlueFitness”.
