** ** 
Requisitos funcionais:
** **

|Identificador|Nome|Descrição| Status|
| --- | --- |--- |---|
| RF1 | Lista Colaboradores | Sistema deve exibir para o usuário os colaboradores que estiverem cadastrados demonstrando seu **nome completo, matrícula e e-mail**|<ul><li>[x] To-do</li><li>[ ] Doing</li><li>[ ] Done</li></ul>|


|Identificador|Nome|Descrição|Status|
| --- | --- |--- |---|
| RF2 | Lista recursos | Sistema deve exibir para o usuário os recursos cadastrados, dada ao opção de aplicar filtros de três tipos de exibição: **equipamentos móveis, espaços físicos e itens de mobília**. Essa mesma lista deve demonstrar o **nome, quantidade, código numérico, preço e tipo** do recurso.|<ul><li>[x] To-do</li><li>[ ] Doing</li><li>[ ] Done</li></ul>|

|Identificador|Nome|Descrição|Status|
| --- | --- |--- |---|
| RF3 | Lista Reservas | Sistema deve exibir para o usuário as reservas feitas por colaboradores com os resultados com filtro por **período de tempo**. **Reservas antigas** devem ter **seus respectivos custos** e **futuras reservas** precisam ter uma **simulação de quanto custaria** para ser feita a reserva. Dentro da lista de reservas, juntamente com a reserva individual, deve ser apresentado o **custo total** das reservas feitas no período selecionado. Deve ser demonstrado pelo sistema o **código numérico** da reserva, **o colaborador**, **recursos reservados** e, por fim, **o período de reserva**|<ul><li>[x] To-do</li><li>[ ] Doing</li><li>[ ] Done</li></ul>|

|Identificador|Nome|Descrição|Status|
| --- | --- |--- |---|
| RF4| Lista do custo total por colaborador | Sistema deve exibir para o usuário o custo total que foi gerado por cada colaborador, ou seja, a soma de todos os recursos que o colaborador "alugou" |<ul><li>[x] To-do</li><li>[ ] Doing</li><li>[ ] Done</li></ul>|

|Identificador|Nome|Descrição|Status|
| --- | --- |--- |---|
| RF5  | Lista de custo total por recurso | Sistema deve exibir para o usuário o **custo total** para **cada recurso**, ou seja, a soma do valor de todas as vezes em que o recurso foi alugado|<ul><li>[x] To-do</li><li>[ ] Doing</li><li>[ ] Done</li></ul>|

|Identificador|Nome|Descrição|Status|
| --- | --- |--- |---|
| RF6| Criação Reserva | Sistema deve permitir que o usuário **crie reserva de recursos** em que haja um **colaborador**, **recursos**, **quantidades** e **período** de reserva para **cada** recurso. Sistema **obrigatoriamente** deve garantir que a **reserva** não contenha quantidades indisponíveis de recurso, não esteja alocada a outra reserva no mesmo período e nem que seja possível reservar algo para o passado.|<ul><li>[x] To-do</li><li>[ ] Doing</li><li>[ ] Done</li></ul>|

|Identificador|Nome|Descrição|Status|
| --- | --- |--- |---|
| RF7 | Exclusão Reserva | Sistema deve permitir que o usuário faça a *exclusão de reserva* que não esteja no presente, mas no **prazo futuro**. Reservas **já concluídas** não devem ter opção ou serem optáveis para exclusão|<ul><li>[x] To-do</li><li>[ ] Doing</li><li>[ ] Done</li></ul>|

|Identificador|Nome|Descrição|Status|
| --- | --- |--- |---|
| RF8 | Alteração de Reserva | Sistema deve permitir que o usuário faça a *alteração de uma reserva* que não esteja no presente, mas no **prazo futuro**. Reservas **já concluídas** não devem ter opção ou serem optáveis para edição|<ul><li>[x] To-do</li><li>[ ] Doing</li><li>[ ] Done</li></ul>|

|Identificador|Nome|Descrição|Status|
| --- | --- |--- |---|
| RF9 | Cálculo de custo | Sistema deve permitir que o usuário faça uma alteração o tempo que quiser nos custos destinados aos seguintes recursos: espaços físicos, mobília, equipamentos móveis|<ul><li>[x] To-do</li><li>[ ] Doing</li><li>[ ] Done</li></ul>|


** ** 
Requisitos não funcionais:
** ** 

|Identificador|Identificado associado|Nome|Descrição|
| --- | --- |--- |--- |
| RNF1|RF6| Tempo Mínimo de Reserva | Tempo mínimo de reserva para **espaços físicos e equipamentos móveis** é de **1 dia**. Para **Mobília**, o mínimo é 4. |

|Identificador| Identificado associado|Nome|Descrição|
| --- | --- |--- |--- |
| RNF2 |RF2| Classificar Recursos | Os recursos **devem** ser classificados como **espaços físicos, itens de mobília** ou **equipamentos móveis**. |

|Identificador|Identificado associado|Nome|Descrição|
| --- | --- |--- |--- |
| RNF3|RF9 | Cálculo de custos | Quando calcular o custo de reserva de espaços físicos, deve ser verificado: Custo padrão do metro quadrado e adicional por assento. (Ambos são globais e podem sofrer mudanças pelo usuário). Para **Mobília e móveis**  utilizar o custo unitário diário |
