# Comandos de inserção de pelo menos 2 tuplas em cada tabela criada.
Insert into animal (nome,especie,idade,raca,vacinacao,porte,cor,cod_animal)

Values('Luna','canina',2,'vira-lata','em dia','médio','caramelo', 1);

Insert into animal (nome,especie,idade,raca,vacinacao,porte,cor,cod_animal)

Values('Magali','felino',3,'vira-lata','em dia','pequeno','mesclada', 2);

Insert into pessoa (nome,CPF,RG,idade,telefone,cod_pessoa)

Values ('Alícia Tanski',11111111111,444444, 19, 999999,1);

Insert into pessoa (nome,CPF,RG,idade,telefone,cod_pessoa)

Values ('Thiago Goulart',22222222,4454444, 19, 699999,2);

Insert into endereco (cod_pessoa,cidade,CEP,bairro,rua,numero,complemento,cod_endereco)

Values (1,'Nova Santa Rita',92480000,'Berto Cirio','Livino Antonio',123,'não tem',1)

Insert into endereco (cod_pessoa,cidade,CEP,bairro,rua,numero,complemento,cod_endereco)

Values (2,'Nova Santa Rita',92459000,'Boqueirão do Caju','Liberdade',122,'setor b',2)

Insert into servico (tipo,preco,cod_servico)

Values ('Banho',20,1)

Insert into servico (tipo,preco,cod_servico)

Values ('Tosa',25,2)

Insert into cliente (cod_pessoa,cod_cliente)

Values (1,2)

Insert into cliente (cod_pessoa,cod_cliente)

Values (1,1)

Insert into funcionario (cod_funcionario,cod_pessoa)

Values (1,2)

Insert into funcionario (cod_funcionario,cod_pessoa)

Values (2,1)

Insert into veterinario (cod_veterinario,universidade,cod_funcionario)

Values (1,'Ulbra',2)

Insert into veterinario (cod_veterinario,universidade,cod_funcionario)

Values (2,'Universidade Ritter dos Reis',1)