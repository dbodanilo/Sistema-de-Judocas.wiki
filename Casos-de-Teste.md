![](Pictures/10000000000000F20000010184FB10BE89CDBDB7.png)

|                                         |                 |                       |
| --------------------------------------- | --------------- | --------------------- |
| Tabela de cenários : E1 Adicionar Aluno |                 |                       |
| Cenário 1                               | Fluxo Principal |                       |
| Cenário 2                               | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 3                               | Fluxo Principal | Fluxo Alternativo 6.b |

|                    |                                       |                                     |                                                  |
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

**Roteiro Cenário 1**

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

**Roteiro Cenário 2**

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

**Roteiro Cenário 3**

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

![](Pictures/100000000000009800000101BE5E46F1EE99FCB1.png)

|                                      |                 |                       |
| ------------------------------------ | --------------- | --------------------- |
| Tabela de cenários : E2 Buscar Aluno |                 |                       |
| Cenário 1                            | Fluxo Principal |                       |
| Cenário 2                            | Fluxo Principal | Fluxo Alternativo 4.a |

|              |                                               |                                                 |
| ------------ | --------------------------------------------- | ----------------------------------------------- |
| Botão        | Buscar                                        | Buscar                                          |
| Pós-condição | Sistema encontra registro do aluno encontrado | Sistema envia mensagem de Aluno não encontrado. |

**Roteiro Cenário 1**

Pré-condição: O aluno Luis Assis já deve estar cadastrado no sistema.

1.  Estando na tela inicial, selecionar a opção “Buscar Aluno” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do Aluno
    para busca:
    
    1.  > Registro FPIJ ( manter em branco): ””
    
    2.  > nome: Luis Assis

> 

1.  Confirmar o cadastro clicando no botão “Buscar”.
2.  Verificar se o Sistema retornou o aluno com o nome informado (Luis
    Assis).

**Roteiro Cenário 2**

1.  Estando na tela inicial, selecionar a opção “Buscar Aluno” no
    sistema.

2.  Após a abertura da página de cadastro preencher os dados do Aluno
    para busca:
    
    1.  > Registro FPIJ ( manter em branco): ””
    
    2.  > nome: José Roberto

> 

1.  Confirmar o cadastro clicando no botão “Buscar”.
2.  O sistema deve informar que o Aluno não foi encontrado.

![](Pictures/10000000000000F200000101C9CD81ADE55D1AE7.png)

|                                         |                 |                       |
| --------------------------------------- | --------------- | --------------------- |
| Tabela de cenários : E2 Atualizar Aluno |                 |                       |
| Cenário 1                               | Fluxo Principal |                       |
| Cenário 2                               | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3                               | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4                               | Fluxo Principal | Fluxo Alternativo 6.b |

|                     |                                |                                |                                     |                                                             |
| ------------------- | ------------------------------ | ------------------------------ | ----------------------------------- | ----------------------------------------------------------- |
| Informação Alterada | válido                         | qualquer                       | não informado                       | inválida                                                    |
| Botão Buscar        | não pressionado                | pressionado                    | não pressionado                     | não pressionado                                             |
| Botão Alterar       | pressionado                    | pressionado                    | pressionado                         | pressionado                                                 |
| Pós-condição        | Altera as informações do Aluno | Altera as informações do Aluno | Erro: dados inválidos, volta início | Erro: dados obrigatórios não foram fornecidos, volta início |
