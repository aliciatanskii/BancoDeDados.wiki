1.	Altere o tamanho do complemento do endereço para 100.

            ALTER TABLE endereco 

            MODIFY (complemento VARCHAR2(100)) 

2.	Exclua a coluna idade na tabela pessoa e adicione a coluna data_nasc.

ALTER TABLE pessoa 
DROP COLUMN idade  

ALTER TABLE pessoa 
ADD (data_nasc date) 
        

  









