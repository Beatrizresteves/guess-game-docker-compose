# Guess Game - Docker Compose

Este repositório sobe o jogo de adivinhação do https://github.com/fams/guess_game usando Docker Compose, com os seguintes containers:

- postgres: banco de dados do jogo
- backend: aplicação Flask, rodando com 2 réplicas
- frontend: NGINX servindo o React e fazendo o proxy reverso para o backend

O código do jogo não foi alterado. Só foram adicionados os Dockerfiles, o docker-compose.yml e a configuração do NGINX.

## Como rodar

É preciso ter o Docker com o Compose v2 (o Docker Desktop já vem com ele).

```bash
git clone https://github.com/Beatrizresteves/guess-game-docker-compose.git
cd guess-game-docker-compose
docker compose up -d --build
```

Depois de subir, o jogo fica disponível em:

http://localhost:8080

A primeira execução demora um pouco por causa do build do frontend. Dá para acompanhar com `docker compose ps`. O frontend só sobe depois que o postgres e o backend aparecem como healthy.

Se a porta 8080 já estiver em uso, crie um arquivo `.env` na raiz do projeto com:

```
FRONTEND_PORT=8082
```

e acesse http://localhost:8082.

Para parar os containers use `docker compose down`. Os dados do banco continuam no volume. Para apagar tudo, inclusive os dados, use `docker compose down -v`.

## Arquivos

- `docker-compose.yml`: serviços, redes, volume, healthchecks e restart
- `Dockerfile`: imagem do backend (Python 3.12)
- `frontend/Dockerfile`: build do React com Node 18 e imagem final com NGINX
- `frontend/nginx.conf`: proxy reverso e balanceamento de carga

## Decisões do projeto

### Backend

Usei a imagem python:3.12-slim, que é a versão em que o projeto foi desenvolvido. A aplicação lê a configuração de variáveis com o prefixo FLASK_, então o tipo de banco e os dados de conexão são passados pelo docker-compose.yml (FLASK_DB_TYPE=postgres, FLASK_DB_HOST=postgres etc.), sem precisar mexer no código.

### Frontend

O Dockerfile do frontend tem dois estágios. No primeiro, o node:18.17.0-alpine faz o build do React. No segundo, só a pasta build vai para uma imagem nginx:1.28-alpine, junto com o nginx.conf. Assim a imagem final não carrega o Node nem o node_modules.

O React é compilado com REACT_APP_BACKEND_URL=/api. O navegador faz as chamadas para o mesmo endereço do site e o NGINX repassa para o backend, então não fica nenhum host ou porta fixo no frontend.

### Redes

Criei duas redes:

- application_network, entre o frontend e o backend
- database_network, entre o backend e o postgres, marcada como internal

Assim o frontend não tem acesso ao banco e o postgres não fica exposto. O único serviço com porta publicada no host é o frontend.

### Volume

Os dados do postgres ficam no volume postgres_data, montado em /var/lib/postgresql/data. Como é um volume nomeado, ele não é apagado quando os containers são removidos ou recriados com outra versão da imagem, só com `docker compose down -v`.

### Balanceamento de carga

O backend está com `deploy.replicas: 2`. O DNS interno do Docker devolve o IP das duas réplicas para o nome `backend`, e o NGINX usa isso no upstream:

```nginx
upstream backend_pool {
    zone backend_pool 64k;
    resolver 127.0.0.11 valid=10s ipv6=off;
    server backend:5000 resolve max_fails=1 fail_timeout=10s;
}
```

O `resolve` faz o NGINX consultar o DNS de novo a cada 10 segundos, então ele percebe quando uma réplica é recriada com outro IP ou quando o número de réplicas muda (por exemplo com `docker compose up -d --scale backend=3`). Esse parâmetro só funciona nas versões mais novas do NGINX, por isso usei a 1.28.

A distribuição é round-robin, que é o padrão do NGINX. Se uma réplica não responder, o `proxy_next_upstream` manda a requisição para a outra e a réplica com problema fica fora por 10 segundos.

Também adicionei o header X-Backend nas respostas da API, com o IP da réplica que respondeu, para dar para ver o balanceamento funcionando.

### Reinício automático

Todos os serviços estão com `restart: unless-stopped`, então se algum container cair o Docker sobe ele de novo.

O postgres e o backend têm healthcheck (pg_isready e GET /health). Com `depends_on` e `condition: service_healthy`, o backend só inicia depois que o banco está pronto e o frontend só depois que o backend está respondendo.

## Atualização dos componentes

As versões das imagens ficam em variáveis no docker-compose.yml, com valor padrão:

| Variável | Padrão | Uso |
|---|---|---|
| POSTGRES_VERSION | 16 | versão do postgres |
| BACKEND_VERSION | 1.0.0 | tag da imagem do backend |
| FRONTEND_VERSION | 1.0.0 | tag da imagem do frontend |
| FRONTEND_PORT | 8080 | porta do jogo no host |
| DB_PASSWORD | guess_password | senha do banco |

Para atualizar um componente basta mudar a variável no `.env` e subir o serviço de novo.

Backend, depois de atualizar o código:

```bash
# no .env: BACKEND_VERSION=1.1.0
docker compose up -d --build backend
```

O compose gera a imagem guess-backend:1.1.0 e recria as réplicas. A imagem 1.0.0 continua no disco, então para voltar é só colocar BACKEND_VERSION=1.0.0 de novo e rodar `docker compose up -d backend`.

O frontend funciona do mesmo jeito, usando FRONTEND_VERSION.

Postgres:

```bash
# no .env: POSTGRES_VERSION=16.6
docker compose up -d postgres
```

Os dados continuam no volume. Isso vale para versões dentro da mesma major (16.x). Para trocar de major, por exemplo de 16 para 17, o formato dos dados muda, então antes precisa fazer um backup com pg_dump, apagar o volume, subir a versão nova e restaurar o backup com psql.

## Testando

Balanceamento: rodar algumas vezes e ver o IP mudar.

```bash
curl -s -o /dev/null -D - http://localhost:8080/api/health | grep -i x-backend
```

Persistência: criar um jogo, rodar `docker compose down` e depois `docker compose up -d`, e tentar adivinhar com o mesmo game_id.

Reinício: derrubar o processo de uma das réplicas e ver ela voltar no `docker compose ps`. Enquanto isso o jogo continua funcionando pela outra.

```bash
docker compose exec backend sh -c "kill -INT 1"
docker compose ps backend
```

## Como jogar

1. Acesse http://localhost:8080, digite uma senha e envie
2. Copie o game_id gerado
3. Na página Breaker, informe o game_id e tente adivinhar a senha
