1.	Altere o tamanho do complemento do endereço para 100.

            ALTER TABLE endereco 

            MODIFY (complemento VARCHAR2(100)) 

2.	Altere o tipo da variável preço em serviços de number para number(10,2).
           ALTER TABLE servico 
           MODIFY (preco number2(10.2)) 

ALTER TABLE pessoa 
DROP COLUMN idade  

ALTER TABLE pessoa 
ADD (data_nasc date) 
        
DELETE FROM endereco
WHERE cidade = 'canoas'

DELETE FROM endereco
WHERE cidade = 'canoas'

DELETE FROM veterinario
WHERE universidade = 'ulbra'
  









