Modelo Conceitual:

Pessoa (cod_pessoa, nome, CPF, RG, idade, telefone) 
Endereco (cod_endereco, cod_pessoa, CEP, cidade, bairro, rua, numero, complemento)
	cod_pessoa referência Pessoa
Cliente (cod_cliente, cod_pessoa)
	cod_pessoa referência Pessoa
Funcionario (cod_funcionario, cod_pessoa)
	cod_pessoa referência Pessoa
Veterinario (cod_veterinario, cod_funcionario, universidade)
	cod_funcionario referência Funcionario
Animal (cod_animal, nome, raca, idade, vacinacao, porte, cor)
Servico (cod_servico, tipo, preco)
Cliente_Animal (cod_cliente, cod_animal)
	cod_cliente referência Cliente
	cod_animal referência Animal
Animal_Servico (cod_animal, cod_servico)
	cod_animal referência Animal
	cod_servico referência Servico
Funcionario_Servico (cod_funcionario, cod_servico)
	cod_funcionario referência Funcionario
	cod_servico referência Servico
Cliente_Servico (cod_cliente, cod_servico)
	cod_cliente referência Cliente
	cod_servico referência Servico

 
# Comando de criação das tabelas:

CREATE TABLE Pessoa(

nome VARCHAR2(50) not null,

CPF NUMBER not null,

RG NUMBER not null,

idade NUMBER not null,

telefone NUMBER not null,

cod_pessoa NUMBER CONSTRAINT pkcod_pessoa PRIMARY KEY);

CREATE TABLE Endereco(

cod_pessoa NUMBER not null,

cidade VARCHAR2(20) not null,

CEP NUMBER not null,

bairro VARCHAR2(50) not null,

rua VARCHAR2(50) not null,

numero NUMBER not null,

complemento VARCHAR2(20),

cod_endereco NUMBER CONSTRAINT pkcod_endereco PRIMARY KEY,

CONSTRAINT fkcod_pessoa FOREIGN KEY(cod_pessoa) REFERENCES Pessoa(cod_pessoa));


CREATE TABLE Animal(

nome VARCHAR2(20) not null,

idade NUMBER not null,

raca VARCHAR2(20) not null,

vacinacao VARCHAR2(50) not null,

porte VARCHAR2(10) not null,

cor VARCHAR2(20) not null,

cod_animal NUMBER CONSTRAINT pkcod_animal PRIMARY KEY);


CREATE TABLE Servico(

tipo VARCHAR2(100) not null,

preco NUMBER not null,

cod_servico NUMBER CONSTRAINT pkcod_servico PRIMARY KEY);


CREATE TABLE Cliente(

cod_pessoa NUMBER not null,

cod_cliente NUMBER CONSTRAINT pkcod_cliente PRIMARY KEY,

CONSTRAINT fkcod_pessoa1 FOREIGN KEY(cod_pessoa) REFERENCES Pessoa(cod_pessoa));


CREATE TABLE Funcionario(

cod_pessoa NUMBER not null,

cod_funcionario NUMBER CONSTRAINT pkcod_funcionario PRIMARY KEY,

CONSTRAINT fkcod_pessoa2 FOREIGN KEY(cod_pessoa) REFERENCES Pessoa(cod_pessoa));


CREATE TABLE Veterinario(

cod_funcionario NUMBER not null,

universidade VARCHAR2(50) not null,

cod_veterinario NUMBER CONSTRAINT pkcod_veterinario PRIMARY KEY,

CONSTRAINT fkcod_funcionario FOREIGN KEY(cod_funcionario) REFERENCES Funcionario(cod_funcionario))

CREATE TABLE Cliente_Animal(

cod_cliente number,

cod_animal number,

constraint pk_clienteAnimal primary key (cod_cliente, cod_animal),

constraint fk_codCliente foreign key(cod_cliente) references Cliente(cod_cliente),

constraint fk_codAnimal foreign key(cod_animal) references Animal(cod_animal))


CREATE TABLE Animal_Servico(

cod_servico number,

cod_animal number,

constraint pk_animalServico primary key (cod_servico, cod_animal),

constraint fk_codServico foreign key(cod_servico) references Servico(cod_servico),

constraint fk_codAnimal foreign key(cod_animal) references Animal(cod_animal))


CREATE TABLE Funcionario_Servico(

cod_servico number,

cod_funcionario number,

constraint pk_animalServico primary key (cod_servico, cod_funcionario),

constraint fk_codServico foreign key(cod_servico) references Servico(cod_servico),

constraint fk_codFuncionario foreign key(cod_funcionario) references Funcionario(cod_funcionario))
