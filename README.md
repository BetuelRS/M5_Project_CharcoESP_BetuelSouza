# CharcoESP

Dashboard web para gerir sensores e as suas leituras, feito no módulo 5 do curso de
Gestão e Programação de Sistemas Informáticos (2026).

## O que tem

- Registo e login de utilizadores, com sessões
- Área de administrador para gerir utilizadores
- Sensores: criar, ver, editar e apagar (CRUD)
- Leituras de cada sensor: criar, ver, editar e apagar
- Gráfico com as leituras dos últimos 30 dias de cada sensor

## Tecnologias

PHP (sem framework), MySQL, HTML, CSS e JavaScript.

## Como correr

1. Ter um servidor local com PHP e MySQL (por exemplo, XAMPP).
2. Criar a base de dados `charco_db` e importar as tabelas:
   ```
   mysql -u root -p -e "CREATE DATABASE charco_db"
   mysql -u root -p charco_db < DataBase/charco_db.sql
   ```
3. Pôr o utilizador e a password do MySQL no `db.php`.
4. Copiar a pasta para o `htdocs` e abrir no browser.

## O que melhoraria

- As palavras-passe estão guardadas em texto simples. O correto é usar
  `password_hash()` no registo e `password_verify()` no login.
- As credenciais da base de dados deviam estar num ficheiro fora do repositório.

Desenvolvido com apoio de ferramentas de IA.
