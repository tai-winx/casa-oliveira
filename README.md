# Estudo de caso: Casa Oliveira


### Itens levantados
* Estoque
* Funcionário
* Venda
* Itens Vendidos
* Pagamento
* Cliente
* Produto
* Lote

## Modelo conceitual

<img src="modeloconceitual..png">

## Normalizações do Banco de Dados Casa Oliveira

### Primeira Normalização
<img src="1normalizacao.png">

### Segunda Normalização
<img src="2normalizacao.png">

### Quarta Normalização
<img src="4normalizacao.png">

## Modelo Lógico
<img src="modelo-logico-casooliveira.png">

## Modelo lógico 
### Modelo de Entidade Relacional (MER)
<img src="modelo-logico-mer.png">

## Modelo Físico de banco de dados
### Script que gera o banco de dados
#### Formato SQL - Structure Query Language

#### Criação e seleção do banco de dados

```sql
     -- Comando para criar banco de dados. Utilizaremos o comando CREATE DATABASE
    CREATE DATABASE casaoliveira;
    -- O comando USE, seleciona o banco de dados que deseja trabalhar
    USE casaoliveira;
```
#### Criação das tabelas do banco de dados

```sql
    -- Criação da tabela Clientes
    CREATE TABLE Clientes(
    id_clientes int auto_increment primary key not null,
    nome_completo varchar(100) not null,
    cpf int unique not null,
    endereco varchar(200) not null,
    data_nascimento date not null,
    telefone char(20) not null,
    email varchar(100)
    );

    CREATE TABLE Funcionarios(
    id_funcionarios int auto_increment primary key not null,
    nome_completo varchar(100) not null,
    cpf int unique not null,
    endereco varchar(200) not null,
    telefone char(20) not null,
    estado_civil enum('casado(a)','Solteiro(a)','Viúvo(a)','União Estável','Outros'),
    data_nascimento date not null,
    dependentes int not null,
    cargo varchar(30) not null,
    turno int not null,
    salario decimal(7,2) not null,
    email varchar(100)
    );

    CREATE TABLE Produtos(
    id_produtos int auto_increment primary key not null,
    nome_produtos varchar(50) not null,
    preco_custo decimal(8,2),
    marca varchar(50),
    fornecedor varchar(255),
    preco_venda decimal(6,2),
    tipo_produto varchar(40)
    );

    CREATE TABLE Estoques(
    id_estoques int auto_increment primary key not null,
    lotes int not null,
    quantidade int not null,
    setor varchar(40) not null,
    data_entrada date default current_timestamp
    );

    CREATE TABLE Vendas(
    id_vendas int auto_increment primary key not null,
    data date default current_timestamp,
    hora time default current_timestamp,
    clientes int not null,
    funcionarios int not null,
    total decimal(8,2)
    );

    CREATE TABLE Itens_Vendidos(
    id_itens_vendidos int auto_increment primary key not null,
    quantidade int default 1 not null,
    vendas int not null,
    codigo_produtos int not null,
    desconto decimal(5,2),
    subtotal decimal(6,2) not null
    );

    CREATE TABLE Pagamentos(
    id_pagamentos int auto_increment primary key not null,
    valor_pago decimal(8,2) not null,
    bandeiras varchar(20),
    forma_pagamento enum('Pix','Dinheiro','Crédito','Débito','Alimentação','Refeição'),
    data_hora datetime default current_timestamp,
    troco decimal(5,2),
    vendas int not null
    );
    
    CREATE TABLE Lotes(
    id_lotes int auto_increment primary key not null,
    produtos int not null,
    data_fabricacao date not null,
    data_validade date not null
    );
```

#### Alteração das tabelas; Criação dos relacionamentos

```sql 
    /*
    Vamos criar os relacionamentos entre as tabelas.
    Começamos com a tabela Estoques, que faz relação com a tabela de lotes. Os dados são trocados entre os campos Lotes(tabela estoque) e id_lotes(tabela lotes).

    Alteramos a estrutura da tabela estoque para adicionar uma chave estrangeira e, também uma restrição com um nome para indentificar o relacionamento.
    O comando add contraint indica a adição da restrição do relacionamento seguido pelo nome da restrição.
    Veja que foi adotado o padrão fk-> para indicar chave estrangeira e pk-> para indicar chave primária o comando Foreingn key diz qual o campo é chave estrangeira
    e o comando references indica qual é a tabela e o campo que são chave primária
    */

    /*
    Chaves:
    PK: Chave primária
    FK: Chave estrangeira 
    UK: Chave única
     */

    ALTER TABLE Estoques
    add constraint `fk_estoques_pk_lotes`
    foreign key estoques(`lotes`)
    references lotes(`id_lotes`);

    ALTER TABLE Vendas
    add constraint `fk_vendas_pk_clientes`
    foreign key vendas(`clientes`)
    references clientes(`id_clientes`);

    ALTER TABLE Vendas
    add constraint `fk_vendas_pk_funcionarios`
    foreign key vendas(`funcionarios`)
    references funcionarios(`id_funcionarios`);

    ALTER TABLE itens_vendidos
    add constraint `fk_itens_vendidos_pk_vendas`
    foreign key itens_vendidos(`vendas`)
    references vendas(`id_vendas`);

    ALTER TABLE itens_vendidos
    add constraint `fk_itens_vendidos_pk_produtos`
    foreign key itens_vendidos(`codigo_produtos`)
    references produtos(`id_produtos`);

    ALTER TABLE pagamentos
    add constraint `fk_pagamentos_pk_vendas`
    foreign key pagamentos(`vendas`)
    references vendas(`id_vendas`);

    ALTER TABLE lotes
    add constraint `fk_lotes_pk_produtos`
    foreign key lotes(`produtos`)
    references produtos(`id_produtos`);
```