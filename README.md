<p align="center"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></p>

# Projeto de Aula: Portal de Notícias com Laravel, Debugbar e Redis

Este projeto foi desenvolvido durante uma aula prática para demonstrar conceitos fundamentais do framework Laravel, além do uso das ferramentas Debugbar e Redis. O objetivo principal foi criar um objeto simples de notícias, permitindo aos alunos aprenderem sobre armazenamento em cache, depuração e boas práticas de desenvolvimento em Laravel.

## Funcionalidades

- Cadastro e listagem de notícias.
- Utilização do Redis para cache das notícias.
- Uso do Laravel Debugbar para depuração e análise de performance.

## Tecnologias Utilizadas

- [Laravel](https://laravel.com/)
- [Laravel Debugbar](https://github.com/barryvdh/laravel-debugbar)
- [Redis](https://redis.io/)

## Como Executar

1. Clone o repositório.
2. Instale as dependências com `composer install`.
3. Configure o arquivo `.env` com as credenciais do Redis.
4. Execute as migrations com `php artisan migrate`.
5. Rode o seeder de notícias com `php artisan db:seed --class=NoticiaSeeder`.
6. Inicie o servidor com `php artisan serve`.

### Como o cache é utilizado

O cache das notícias é feito automaticamente usando o Redis. Ao acessar a listagem de notícias, o sistema verifica se já existe um cache salvo; caso contrário, busca do banco de dados e armazena no Redis para as próximas requisições, melhorando a performance.

## Aprendizados

- Como criar rotas, controllers e models no Laravel.
- Como integrar o Redis para cache de dados.
- Como utilizar o Debugbar para identificar gargalos e monitorar queries.

## Contribuição

Este projeto é apenas para fins educacionais. Sinta-se à vontade para explorar, modificar e experimentar!

## Licença

Distribuído sob a licença [MIT](https://opensource.org/licenses/MIT).
