create database memosdb;

use memosdb;

LIBRETA
-------
create table libreta(
id int not null auto_increment,
texto varchar(100) not null,
fechaCreacion varchar(50),
fechaModificacion varchar(50),
borrado boolean default false,
primary key (id)) engine=innodb;

insert into libreta (texto, borrado) values ("ejemplo1", false);

SUBLIBRETA
----------
create table sublibreta(
id int not null auto_increment,
idLibreta int not null,
texto varchar(100) not null,
fechaCreacion varchar(50),
fechaModificacion varchar(50),
borrado boolean default false,
primary key (id)) engine=innodb;

insert into sublibreta (idlibreta, texto, borrado) values (1, "ejemplo su
blibreta 1", false);