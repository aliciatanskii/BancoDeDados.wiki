1.	Altere o tamanho do complemento do endereço para 100.

            `ALTER TABLE endereco `

            `MODIFY (complemento VARCHAR2(100)) `

2.	Altere o tipo da variável preço em serviços de number para number(10,2).

          ` ALTER TABLE servico `
 
          `MODIFY (preco number2(10.2)) `


3. Delete a coluna Idade.

`ALTER TABLE pessoa `

`DROP COLUMN idade  `

4. Adicione a coluna data_nasc

`ALTER TABLE pessoa `

`ADD (data_nasc date) `
        
5. Delete todos os endereços onde a cidade for Canoas

`DELETE FROM endereco`

`WHERE cidade = 'canoas'`

6.Delete todos os veterinários que estudaram na universidade Ulbra.

`DELETE FROM veterinario`

`WHERE universidade = 'ulbra'`
  









