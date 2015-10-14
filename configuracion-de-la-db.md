create database memosdb;

use memosdb;

create table libreta(
id int not null auto_increment,
texto varchar(100) not null,
fechaCreacion varchar(50),
fechaModificacion varchar(50),
borrado boolean,
primary key (id)) engine=innodb;

insert into libreta (texto, borrado) values ("ejemplo1", false);