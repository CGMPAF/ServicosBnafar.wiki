# Descrição das colunas

1. **Nome do parâmetro:** identificação do campo.
2. **Tipo de dado:** determina o tipo de valor que o atributo poderá armazenar. Exemplo: número, texto, data.
3. **Cardinalidade:** descreve o número de vezes que o elemento pode/deve aparecer. Assim:
   1. **[0..1]** – indica que o elemento é opcional e, se ocorrer, só deve aparecer uma vez.
   2. **[1..1]** – indica que o elemento é obrigatório e deve estar presente uma única vez.
   3. **[0..N]** – indica que o elemento é opcional e pode ocorrer várias vezes.
   4. **[1..N]** – indica que o elemento é obrigatório, deve aparecer uma vez e pode ocorrer várias vezes.
4. **Tamanho:** são utilizadas para garantir a exatidão e consistência dos dados. O domínio indica os possíveis valores de um atributo. 
5. **Mensagem (MSG):** mensagem a ser apresentada quando ocorrer uma inconsistência frente a uma validação. As mensagens previstas estão descritas [aqui](https://github.com/CGMPAF/ServicosBnafar/wiki/Mensagens-de-erro).
6. **Domínio (DOM):** possíveis valores para o campo. Os domínios podem ser consultados [aqui](https://github.com/CGMPAF/ServicosBnafar/wiki/Dom%C3%ADnios).
7. **Descrição:** informações adicionais sobre o campo.

# Descrição dos campos

