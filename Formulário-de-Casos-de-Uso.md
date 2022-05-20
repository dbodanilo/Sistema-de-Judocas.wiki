Formulário de Casos de Uso

Preparado por 

Preparado para 

Versão 

Data: 

Histórico de Revisões

|      |        |       |           |
| ---- | ------ | ----- | --------- |
| Data | Versão | Autor | Descrição |
|      |        |       |           |
|      |        |       |           |
|      |        |       |           |
|      |        |       |           |

Revisões do Documento

|      |        |                 |                          |
| ---- | ------ | --------------- | ------------------------ |
| Data | Versão | Nome do Revisor | Informações para Contato |
|      |        |                 |                          |
|      |        |                 |                          |
|      |        |                 |                          |
|      |        |                 |                          |

Aprovação do Documento

|      |        |      |                          |
| ---- | ------ | ---- | ------------------------ |
| Data | Versão | Nome | Informações para Contato |
|      |        |      |                          |
|      |        |      |                          |
|      |        |      |                          |
|      |        |      |                          |

Formulário de Casos de Uso

<table>
<tbody>
<tr class="odd">
<td>Descrição</td>
<td>Registra dados do aluno no sistema</td>
</tr>
<tr class="even">
<td><p>Ator(es)</p></td>
<td><p>Primário: Secretário</p>
<p>Secundário:Aluno, Professor</p></td>
</tr>
<tr class="odd">
<td>Prioridade</td>
<td>Alta</td>
</tr>
<tr class="even">
<td>Risco</td>
<td>Baixo</td>
</tr>
<tr class="odd">
<td>Pre-condições / Suposições</td>
<td><p>1. O secretário está com o sistema iniciado na tela principal.</p>
<p>2. A taxa de filiação já foi paga;</p></td>
</tr>
<tr class="even">
<td>Trigger</td>
<td>O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação;</td>
</tr>
<tr class="odd">
<td>Fluxo de Eventos</td>
<td><p>1. O Aluno ou Professor solicita filiação de um aluno;</p>
<p>2. O Secretário seleciona a opção “Cadastrar Aluno” do sistema;</p>
<p>3. O Sistema exibe a tela de cadastro de alunos;</p>
<p>4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado;</p>
<p>5. O Secretário insere os dados do Aluno no sistema;</p>
<p>6. O Secretário seleciona a opção “Confirmar Cadastro”;</p>
<p>7. O Sistema confirma a filiação do Aluno e fornece o número de filiado;</p></td>
</tr>
<tr class="even">
<td>Fluxo Alternativo</td>
<td><p>6.a Dados inválidos foram fornecidos</p>
<p>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;</p>
<p>6.a.2 Retorna para o passo 3.</p>
<p>6.b Dados obrigatórios não foram fornecidos</p>
<p>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p>
<p>6.b.2 Retorna para o passo 3.</p></td>
</tr>
<tr class="odd">
<td>Pós-condições</td>
<td>1. O Sistema emitir carteira de filiado</td>
</tr>
<tr class="even">
<td>Requisitos não-funcionais relacionados</td>
<td><p>E1-1. Usabilidade</p>
<p>E1-2. Confiabilidade</p></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>Descrição</td>
<td>Pesquisa por alunos cadastrados no sistema</td>
</tr>
<tr class="even">
<td>Ator(es)</td>
<td>Primário: Secretário</td>
</tr>
<tr class="odd">
<td>Prioridade</td>
<td>Alta</td>
</tr>
<tr class="even">
<td>Risco</td>
<td>Baixo</td>
</tr>
<tr class="odd">
<td>Pre-condições / Suposições</td>
<td><p>1. Já existem alunos cadastrados no sistema;</p>
<p>2. O secretário já sabe qual aluno vai buscar e algumas dados sobre ele;</p>
<p>3. O secretário está com o sistema iniciado na tela principal.</p></td>
</tr>
<tr class="even">
<td>Trigger</td>
<td>O Secretário necessecita dos dados de um aluno; Atualização de aluno;</td>
</tr>
<tr class="odd">
<td>Fluxo de Eventos</td>
<td><p>1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema;</p>
<p>2. O Sistema exibe a tela de busca de alunos;</p>
<p>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;</p>
<p>4. O Secretário seleciona a opção “Buscar”;</p>
<p>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.</p></td>
</tr>
<tr class="even">
<td>Fluxo Alternativo</td>
<td><p>4.a O Sistema não encontrou nenhum Aluno com os dados informados</p>
<p>4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos;</p>
<p>4.a.2 Retorna para o passo 2.</p></td>
</tr>
<tr class="odd">
<td>Pós-condições</td>
<td></td>
</tr>
<tr class="even">
<td>Requisitos não-funcionais relacionados</td>
<td><p>E1-1. Performance</p></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>Descrição</td>
<td>Atualiza os dados pessoais de um aluno previamente cadastrado no sistema.</td>
</tr>
<tr class="even">
<td><p>Ator(es)</p></td>
<td><p>Primário: Secretário</p>
<p>Secundário:Aluno, Professor</p></td>
</tr>
<tr class="odd">
<td>Prioridade</td>
<td>Alta</td>
</tr>
<tr class="even">
<td>Risco</td>
<td>Baixo</td>
</tr>
<tr class="odd">
<td>Pre-condições / Suposições</td>
<td><p>1. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema;</p>
<p>2. O secretário está com o sistema iniciado na tela principal.</p></td>
</tr>
<tr class="even">
<td>Trigger</td>
<td>Mudanças nos dados pessoais do Aluno são notificados ao Secretário por Professor ou Aluno.</td>
</tr>
<tr class="odd">
<td>Fluxo de Eventos</td>
<td><p>1. O Secretário seleciona a opção “Atualizar Aluno” no sistema;</p>
<p>2. O Sistema exibe a tela de atualização de alunos;</p>
<p>3. O Secretário fornece ao sistema o número de registro do Aluno a ser atualizado;</p>
<p>4. O Sistema exibe os dados do Aluno a ser atualizado;</p>
<p>5. O Secretário fornece os novos dados do Aluno;</p>
<p>6. O Secretário seleciona a opção “Atualizar Dados”</p>
<p>7. O Sistema confirma a atualização dos dados do Aluno;</p></td>
</tr>
<tr class="even">
<td>Fluxo Alternativo</td>
<td><p>3.a. O Secretário não sabe o número de registro do Aluno</p>
<p>3.a.1 O Secretário seleciona a opção “Procurar Aluno”</p>
<p>3.a.2 O Sistema mostra a tela de busca de alunos;</p>
<p>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;</p>
<p>3.a.4 O Secretário seleciona a opção “Buscar”;</p>
<p>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.</p>
<p>3.a.6 O Secretário seleciona o Aluno que está procurando</p>
<p>6.a Dados inválidos foram fornecidos</p>
<p>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;</p>
<p>6.a.2 Retorna para o passo 3.</p>
<p>6.b Dados obrigatórios não foram fornecidos</p>
<p>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p>
<p>6.b.2 Retorna para o passo 3.</p></td>
</tr>
<tr class="odd">
<td>Pós-condições</td>
<td></td>
</tr>
<tr class="even">
<td>Requisitos não-funcionais relacionados</td>
<td><p>E1-1. Usabilidade</p>
<p>E1-2. Confiabilidade</p></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>Descrição</td>
<td>Registra um professor no sistema</td>
</tr>
<tr class="even">
<td><p>Ator(es)</p></td>
<td><p>Primário: Secretário</p>
<p>Secundário: Professor</p></td>
</tr>
<tr class="odd">
<td>Prioridade</td>
<td>Alta</td>
</tr>
<tr class="even">
<td>Risco</td>
<td>Baixo</td>
</tr>
<tr class="odd">
<td>Pre-condições / Suposições</td>
<td><p>1. O secretário está com o sistema iniciado na tela principal.</p>
<p>2. O Professor foi autorizado pela Federação para ministar aulas de judô;</p></td>
</tr>
<tr class="even">
<td>Trigger</td>
<td>O Professor solicita ao secretário sua filiação;</td>
</tr>
<tr class="odd">
<td>Fluxo de Eventos</td>
<td><p>1. O Professor solicita seu cadastro;</p>
<p>2. O Secretário seleciona a opção “Cadastrar Professor” no sistema;</p>
<p>3. O Sistema exibe a tela de cadastro de professores;</p>
<p>4. Se o Professor já tem registro no Sistema como Aluno</p>
<p>  4.1 O Secretário seleciona a opção “Buscar Filiado”;</p>
<p>  4.2 O Sistema mostra a tela de busca de filiados;</p>
<p>  4.3 O Secretário informa os dados que sabe sobre o Professor;</p>
<p>  4.4 O Secretário seleciona a opção “Buscar”</p>
<p>  4.5 O Sistema mostra uma lista de possíveis Professores;</p>
<p>  4.6 O Secretário seleciona o professor que está procurando;</p>
<p>5. Senão</p>
<p>  5.1 O Secretário insere os dados do Professor ao Sistema;</p>
<p>6. O Secretário insere as Entidades em que o professor ministra aulas;</p>
<p>7. O Secretário seleciona a opção “Confirmar Cadastro”;</p>
<p>8. O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo;</p></td>
</tr>
<tr class="even">
<td>Fluxo Alternativo</td>
<td><p>4.4.a O Sistema não encontra nenhum Professor</p>
<p>4.4.a.1 O Sistema informa que não encontrou nenhum resultado para aquela busca;</p>
<p>4.4.a.1 Retorna para o passo 4.2</p>
<p>7.a Dados inválidos foram fornecidos</p>
<p>7.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;</p>
<p>7.a.2 Retorna para o passo 3.</p>
<p>7.b Dados obrigatórios não foram fornecidos</p>
<p>7.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p>
<p>7.b.2 Retorna para o passo 3.</p></td>
</tr>
<tr class="odd">
<td>Pós-condições</td>
<td></td>
</tr>
<tr class="even">
<td>Requisitos não-funcionais relacionados</td>
<td><p>E1-1. Usabilidade</p>
<p>E1-2. Confiabilidade</p></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>Descrição</td>
<td>Pesquisa por professores cadastrados no sistema</td>
</tr>
<tr class="even">
<td>Ator(es)</td>
<td>Primário: Secretário</td>
</tr>
<tr class="odd">
<td>Prioridade</td>
<td>Alta</td>
</tr>
<tr class="even">
<td>Risco</td>
<td>Baixo</td>
</tr>
<tr class="odd">
<td>Pre-condições / Suposições</td>
<td><p>1. Já existem professores cadastrados no sistema;</p>
<p>2. O secretário já sabe qual professor vai buscar e algumas dados sobre ele;</p>
<p>3. O secretário está com o sistema iniciado na tela principal.</p></td>
</tr>
<tr class="even">
<td>Trigger</td>
<td>O Secretário necessecita dos dados de um professor; Atualização de professor;</td>
</tr>
<tr class="odd">
<td>Fluxo de Eventos</td>
<td><p>1. O Secretário seleciona a opção “Pesquisar Professor” no sistema;</p>
<p>2. O Sistema exibe a tela de busca de professores;</p>
<p>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;</p>
<p>4. O Secretário seleciona a opção “Buscar”;</p>
<p>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando.</p></td>
</tr>
<tr class="even">
<td>Fluxo Alternativo</td>
<td><p>4.a O Sistema não encontrou nenhum Professor com os dados informados</p>
<p>4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos;</p>
<p>4.a.2 Retorna para o passo 2.</p></td>
</tr>
<tr class="odd">
<td>Pós-condições</td>
<td></td>
</tr>
<tr class="even">
<td>Requisitos não-funcionais relacionados</td>
<td><p>E1-1. Performance</p></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>Descrição</td>
<td>Atualiza os dados pessoais de um professor previamente cadastrado no sistema.</td>
</tr>
<tr class="even">
<td><p>Ator(es)</p></td>
<td><p>Primário: Secretário</p>
<p>Secundário: Professor</p></td>
</tr>
<tr class="odd">
<td>Prioridade</td>
<td>Alta</td>
</tr>
<tr class="even">
<td>Risco</td>
<td>Baixo</td>
</tr>
<tr class="odd">
<td>Pre-condições / Suposições</td>
<td><p>1. O Secretário sabe o número de registro do Professor, ou sabe outras informações para que possa localizá-lo no sistema;</p>
<p>2. O Secretário está com o sistema iniciado na tela principal.</p></td>
</tr>
<tr class="even">
<td>Trigger</td>
<td>Mudanças nos dados pessoais do Professor são notificados ao Secretário pelo mesmo.</td>
</tr>
<tr class="odd">
<td>Fluxo de Eventos</td>
<td><p>1. O Secretário seleciona a opção “Atualizar Professor” no sistema;</p>
<p>2. O Sistema exibe a tela de atualização de professores;</p>
<p>3. O Secretário fornece ao sistema o número de registro do Professor a ser atualizado;</p>
<p>4. O Sistema exibe os dados do Professor a ser atualizado;</p>
<p>5. O Secretário fornece os novos dados do Professor;</p>
<p>6. O Secretário seleciona a opção “Atualizar Dados”</p>
<p>7. O Sistema confirma a atualização dos dados do Professor;</p></td>
</tr>
<tr class="even">
<td>Fluxo Alternativo</td>
<td><p>3.a. O Secretário não sabe o número de registro do Professor</p>
<p>3.a.1 O Secretário seleciona a opção “Procurar Professor”</p>
<p>3.a.2 O Sistema mostra a tela de busca de professores;</p>
<p>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;</p>
<p>3.a.4 O Secretário seleciona a opção “Buscar”;</p>
<p>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando;</p>
<p>3.a.6 O Secretário seleciona o Professor que está procurando.</p>
<p>6.a Dados inválidos foram fornecidos</p>
<p>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;</p>
<p>6.a.2 Retorna para o passo 3.</p>
<p>6.b Dados obrigatórios não foram fornecidos</p>
<p>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p>
<p>6.b.2 Retorna para o passo 3.</p></td>
</tr>
<tr class="odd">
<td>Pós-condições</td>
<td></td>
</tr>
<tr class="even">
<td>Requisitos não-funcionais relacionados</td>
<td><p>E1-1. Usabilidade</p>
<p>E1-2. Confiabilidade</p></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>Descrição</td>
<td>Registra uma Entidade no sistema</td>
</tr>
<tr class="even">
<td>Ator(es)</td>
<td>Primário: Secretário</td>
</tr>
<tr class="odd">
<td>Prioridade</td>
<td>Alta</td>
</tr>
<tr class="even">
<td>Risco</td>
<td>Baixo</td>
</tr>
<tr class="odd">
<td>Pre-condições / Suposições</td>
<td>1. O secretário está com o sistema iniciado na tela principal.</td>
</tr>
<tr class="even">
<td>Trigger</td>
<td>Uma nova entidade oferecer prática de Judô;</td>
</tr>
<tr class="odd">
<td>Fluxo de Eventos</td>
<td><p>1. O Professor informa que ministra aulas em uma entidade que ainda não está cadastrada no sistema e fornece-lhe os dados sobre a Entidade;</p>
<p>2. O Secretário seleciona a opção “Cadastrar Entidade” no sistema;</p>
<p>3. O Sistema exibe a tela de cadastro de entidades;</p>
<p>4. O Secretário insere os dados da Entidade no Sistema;</p>
<p>5. O Secretário seleciona a opção “Confirmar Cadastro”;</p>
<p>6. O Sistema confirma o cadastro da Entidade.</p></td>
</tr>
<tr class="even">
<td>Fluxo Alternativo</td>
<td><p>5.a Dados inválidos foram fornecidos</p>
<p>5.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;</p>
<p>5.a.2 Retorna para o passo 3.</p>
<p>5.b Dados obrigatórios não foram fornecidos</p>
<p>5.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p>
<p>5.b.2 Retorna para o passo 3.</p></td>
</tr>
<tr class="odd">
<td>Pós-condições</td>
<td></td>
</tr>
<tr class="even">
<td>Requisitos não-funcionais relacionados</td>
<td><p>E1-1. Usabilidade</p>
<p>E1-2. Confiabilidade</p></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>Descrição</td>
<td>Pesquisa por entidades cadastradas no sistema</td>
</tr>
<tr class="even">
<td>Ator(es)</td>
<td>Primário: Secretário</td>
</tr>
<tr class="odd">
<td>Prioridade</td>
<td>Alta</td>
</tr>
<tr class="even">
<td>Risco</td>
<td>Baixo</td>
</tr>
<tr class="odd">
<td>Pre-condições / Suposições</td>
<td><p>1. Já existem entidades cadastradas no sistema;</p>
<p>2. O secretário já sabe qual entidade vai buscar e algumas dados sobre ela;</p>
<p>3. O secretário está com o sistema iniciado na tela principal.</p></td>
</tr>
<tr class="even">
<td>Trigger</td>
<td>O Secretário necessecita dos dados de um entidade; Atualização de entidade;</td>
</tr>
<tr class="odd">
<td>Fluxo de Eventos</td>
<td><p>1. O Secretário seleciona a opção “Pesquisar Entidades” no sistema;</p>
<p>2. O Sistema exibe a tela de busca de entidades;</p>
<p>3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;</p>
<p>4. O Secretário seleciona a opção “Buscar”;</p>
<p>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidadees que o Secretário estava procurando.</p></td>
</tr>
<tr class="even">
<td>Fluxo Alternativo</td>
<td><p>4.a O Sistema não encontrou nenhuma Entidade com os dados informados</p>
<p>4.a.1 O Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos;</p>
<p>4.a.2 Retorna para o passo 2.</p></td>
</tr>
<tr class="odd">
<td>Pós-condições</td>
<td></td>
</tr>
<tr class="even">
<td>Requisitos não-funcionais relacionados</td>
<td><p>E1-1. Performance</p></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>Descrição</td>
<td>Atualiza os dados de uma Entidade previamente cadastrada no sistema.</td>
</tr>
<tr class="even">
<td>Ator(es)</td>
<td>Primário: Secretário</td>
</tr>
<tr class="odd">
<td>Prioridade</td>
<td>Alta</td>
</tr>
<tr class="even">
<td>Risco</td>
<td>Baixo</td>
</tr>
<tr class="odd">
<td>Pre-condições / Suposições</td>
<td>1. O Secretário está com o sistema iniciado na tela principal.</td>
</tr>
<tr class="even">
<td>Trigger</td>
<td>Mudanças nos dados da Entidade são notificados ao Secretário.</td>
</tr>
<tr class="odd">
<td>Fluxo de Eventos</td>
<td><p>1. O Secretário seleciona a opção “Atualizar Entidade” no sistema;</p>
<p>2. O Sistema exibe a tela de atualização de entidades;</p>
<p>3. O Secretário fornece ao sistema o número de registro da Entidade a ser atualizada;</p>
<p>4. O Sistema exibe os dados da Entidade a ser atualizada;</p>
<p>5. O Secretário fornece os novos dados da Entidade;</p>
<p>6. O Secretário seleciona a opção “Atualizar Dados”</p>
<p>7. O Sistema confirma a atualização dos dados da Entidade;</p></td>
</tr>
<tr class="even">
<td>Fluxo Alternativo</td>
<td><p>3.a. O Secretário não sabe o número de registro da Entidade</p>
<p>3.a.1 O Secretário seleciona a opção “Procurar Entidade”</p>
<p>3.a.2 O Sistema mostra a tela de busca de entidades;</p>
<p>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;</p>
<p>3.a.4 O Secretário seleciona a opção “Buscar”;</p>
<p>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando;</p>
<p>3.a.6 O Secretário seleciona a Entidade que está procurando.</p>
<p>6.a Dados inválidos foram fornecidos</p>
<p>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;</p>
<p>6.a.2 Retorna para o passo 3.</p>
<p>6.b Dados obrigatórios não foram fornecidos</p>
<p>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p>
<p>6.b.2 Retorna para o passo 3.</p></td>
</tr>
<tr class="odd">
<td>Pós-condições</td>
<td></td>
</tr>
<tr class="even">
<td>Requisitos não-funcionais relacionados</td>
<td><p>E1-1. Usabilidade</p>
<p>E1-2. Integridade de Dados</p></td>
</tr>
</tbody>
</table>