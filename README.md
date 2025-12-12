# BD_ATIVIDADE-04-Iggor-Lima
CREATE DATABASE escola;
USE escola;

CREATE TABLE alunos(
id int PRIMARY KEY,
nome VARCHAR(100),
idade int,
serie VARCHAR (30)
);

CREATE TABLE professores(
id int PRIMARY KEY,
nome VARCHAR (100),
idade int
);

CREATE TABLE departamentos(
id int PRIMARY KEY,
departamento VARCHAR (50)
);

CREATE TABLE disciplinas(
id int PRIMARY KEY,
nome VARCHAR (50)
);
