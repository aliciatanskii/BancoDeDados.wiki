# Modelo Conceitual:

Pessoa (cod_pessoa, nome, CPF, RG, idade, telefone)

Endereco (cod_endereco, cod_pessoa, CEP, cidade, bairro, rua, numero, complemento)
 cod_pessoa referência Pessoa 

Cliente (cod_cliente, cod_pessoa) cod_pessoa referência Pessoa

Funcionario (cod_funcionario, cod_pessoa) cod_pessoa referência Pessoa 

Veterinario (cod_veterinario, cod_funcionario, universidade) cod_funcionario referência Funcionario 

Animal (cod_animal, nome, raca, idade, vacinacao, porte, cor) 

Servico (cod_servico, tipo, preco) 

Cliente_Animal (cod_cliente, cod_animal) cod_cliente referência Cliente cod_animal referência Animal 

Animal_Servico (cod_animal, cod_servico) cod_animal referência Animal cod_servico referência Servico Funcionario_Servico (cod_funcionario, cod_servico) cod_funcionario referência Funcionario cod_servico referência Servico 

Cliente_Servico (cod_cliente, cod_servico) cod_cliente referência Cliente cod_servico referência Servico