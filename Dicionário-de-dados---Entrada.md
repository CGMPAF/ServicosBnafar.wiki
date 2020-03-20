# Descrição das colunas

1. **Nome do parâmetro:** identificação do parâmetro.
2. **Tipo de dado:** determina o tipo de valor que o atributo poderá armazenar. Exemplo: número, texto, data.
3. **Cardinalidade:** descreve o número de vezes que o elemento pode/deve aparecer. Assim:
   1. **[0..1]** – indica que o elemento é opcional e, se ocorrer, só deve aparecer uma vez.
   2. **[1..1]** – indica que o elemento é obrigatório e deve estar presente uma única vez.
   3. **[0..N]** – indica que o elemento é opcional e pode ocorrer várias vezes.
   4. **[1..N]** – indica que o elemento é obrigatório, deve aparecer uma vez e pode ocorrer várias vezes.
4. **Tamanho:** são utilizadas para garantir a exatidão e consistência dos dados. O domínio indica os possíveis valores de um atributo. 
5. **Mensagem (MSG):** mensagem a ser apresentada quando ocorrer uma inconsistência frente a uma validação. As mensagens previstas estão descritas [aqui](https://github.com/CGMPAF/ServicosBnafar/wiki/Mensagens-de-erro).
6. **Domínio (DOM):** possíveis valores para o parâmetro. Os domínios podem ser consultados [aqui](https://github.com/CGMPAF/ServicosBnafar/wiki/Dom%C3%ADnios).
7. **Descrição:** informações adicionais sobre o parâmetro.

# Descrição dos campos
### 1. URI
/PRODUTO/IBGE/{CODIGOIBGE}/ENTRADA
Nome do parâmetro | Tipo | Cardinalidade | Tamanho | MSG | DOM | Descrição
----------------- | ---- | ------------- | ------- | --- | --- | ---------
**CODIGOIBGE** | Numérico | 1..1 | Apenas 2 ou apenas 6 | N/A | N/A | Código IBGE do Estado ou Município responsável pelo envio.

### 2. Body (JSON)
Nome do parâmetro | Tipo | Cardinalidade | Tamanho | MSG | DOM | Descrição
----------------- | ---- | ------------- | ------- | --- | --- | ---------
**codigo** | Numérico | 0..1 | 15 | N/A | N/A | Identificador criado na base de dados para a inclusão realizada e retornado pelo serviço. Parâmetro deve ser transmitido apenas para os serviços de alteração ou exclusão.

2.1. Atributo: estabelecimento
Nome do parâmetro | Tipo | Cardinalidade | Tamanho | MSG | DOM | Descrição
----------------- | ---- | ------------- | ------- | --- | --- | ---------
**cnes** | Numérico | 1..1 | 7 | MSG06, MSG07, MSG44 | N/A | Código do estabelecimento no Cadastro Nacional de Estabelecimentos de Saúde (CNES).
**tipo** | Numérico | 1..1 | 1 | MSG08 | DM02 | Tipo do estabelecimento.

2.2. Atributo: caracterizacao
Nome do parâmetro | Tipo | Cardinalidade | Tamanho | MSG | DOM | Descrição
----------------- | ---- | ------------- | ------- | --- | --- | ---------
**cnesCnpjDistribuidor** | Numérico | 1..1 | 7 | MSG06, MSG07, MSG44 | N/A | Código do estabelecimento no Cadastro Nacional de Estabelecimentos de Saúde (CNES).
**codigoOrigem** | Numérico | 1..1 | 100 | N/A | N/A | Código do registro do item na base do consumidor.
**dataEntrada** | Data | 1..1 | N/A | MSG11, MSG16, MSG17, MSG18 | N/A | Data de entrada do(s) produto(s) no estabelecimento (YYYY-MM-DD).
**numeroDocumento** | Alfanumérico | 1..1 | 100 | N/A | N/A | Campo com identificação do documento que oficializa a entrada (Número de Nota Fiscal, Número de guia de remessa, entre outros).
**tipoEntrada** | Numérico | 1..1 | 7 | MSG14 | DOMxx | Tipo de entrada do produto no estoque.

2.2. Atributo: itens
Nome do parâmetro | Tipo | Cardinalidade | Tamanho | MSG | DOM | Descrição
----------------- | ---- | ------------- | ------- | --- | --- | ---------
**tipoProduto** | | | | | | 
**codigo** | | | | | | 
**codigoOrigem** | | | | | | 
**siglaProgramaSaude** | | | | | | 
**quantidade** | | | | | | 
**valorUnitario** | | | | | | 