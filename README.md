# Desafio: Implementação de Estrutura com Docker Compose

Unidade 1 da disciplina de Conteinerização e Orquestração com Kubernetes.

> **URL a ser utilizada após o `docker compose up`:**
>
> ## http://localhost:8080
>
> É a única porta que publico no host. Todo o acesso ao sistema, páginas e API, passa por ela.

Montei uma estrutura Docker Compose para o jogo [fams/guess_game](https://github.com/fams/guess_game) com backend Flask, Postgres em volume persistente e um NGINX que serve o frontend React e faz proxy reverso balanceando a carga entre três instâncias do backend.

Não alterei nenhuma linha do código da aplicação. Tudo que escrevi foi em volta dele: os Dockerfiles, a configuração do NGINX e o Compose.

## Endereços

| Caminho | O que responde |
| --- | --- |
| http://localhost:8080 | frontend React, servido pelo NGINX |
| http://localhost:8080/maker | tela de criar um jogo |
| http://localhost:8080/breaker | tela de adivinhar |
| http://localhost:8080/api/create | API, cria o jogo (POST) |
| http://localhost:8080/api/guess/`<game_id>` | API, envia o palpite (POST) |
| http://localhost:8080/api/health | health do backend, atravessa o proxy |

Defini a porta em `APP_PORT`, com padrão 8080. Se a 8080 estiver ocupada na sua máquina, crie um `.env` a partir do `.env.example`, troque o valor e suba de novo. Nenhum outro serviço publica porta, então o Postgres e os backends não ficam expostos no host.

## Requisitos e onde foram atendidos

| Requisito | Solução |
| --- | --- |
| Container do backend Flask | `backend1/2/3`, de `backend/Dockerfile` |
| Container Postgres | serviço `db`, imagem `postgres:16-alpine` |
| NGINX como proxy reverso servindo o React | serviço `web`, de `frontend/Dockerfile` |
| Balanceamento entre instâncias do backend | bloco `upstream` em `nginx/default.conf` |
| Volume separado para o banco | volume nomeado `pgdata` |
| Reinício automático em caso de falha | `restart: unless-stopped` em todos os serviços |
| Facilidade de atualização | versões de imagem parametrizadas, sobrescritas por `.env` |

## Estrutura

```
docker-compose.yml       orquestra os serviços, redes e volume
.env.example             portas, credenciais e versão de cada imagem (opcional)
nginx/default.conf       SPA, proxy reverso e upstream balanceado
backend/Dockerfile       imagem do Flask sob gunicorn
backend/                 código original do guess_game (raiz do upstream)
frontend/Dockerfile      build do React (multi-stage) e imagem final do NGINX
frontend/                código original do guess_game (pasta frontend/)
```

```
                     navegador
                         │  http://localhost:8080
                         ▼
          ┌─────────────────────────────┐
          │  web (NGINX)                │
          │   /      → build do React   │
          │   /api/  → proxy reverso    │
          └─────────────────────────────┘
               │          │          │           frontnet
               ▼          ▼          ▼
         ┌────────┐ ┌────────┐ ┌────────┐
         │backend1│ │backend2│ │backend3│        Flask + gunicorn
         └────────┘ └────────┘ └────────┘
               └──────────┼──────────┘           backnet
                          ▼
                 ┌─────────────────┐
                 │  db (Postgres)  │
                 └─────────────────┘
                          │
                   volume pgdata
```

---

## 1. Instalar e rodar

O único pré-requisito é Docker com Compose v2. Desenvolvi e testei no Docker 28.4.0 com Compose v2.39.2, em Windows 11 com WSL2. Python, Node e Postgres rodam dentro dos containers, não precisa instalar nada disso na máquina.

```bash
git clone https://github.com/Rafasansouza/unidade1-containers-e-kubernetes.git
cd unidade1-containers-e-kubernetes
docker compose up -d --build
```

A primeira execução leva alguns minutos, porque baixa as imagens base e instala as dependências de Python e Node. As seguintes usam cache e sobem em segundos.

**Configuração (opcional).** Não é preciso criar `.env`, porque deixei todos os valores como padrão no próprio `docker-compose.yml`. Se quiser mudar porta, credenciais ou versão de imagem, copie o modelo e edite o que precisar:

```bash
cp .env.example .env
```

**Verificação.** Os cinco serviços devem aparecer como `(healthy)`:

```bash
docker compose ps
```

```
SERVICE    STATUS                    PORTS
backend1   Up 35 seconds (healthy)   5000/tcp
backend2   Up 35 seconds (healthy)   5000/tcp
backend3   Up 37 seconds (healthy)   5000/tcp
db         Up 41 seconds (healthy)   5432/tcp
web        Up 36 seconds (healthy)   0.0.0.0:8080->80/tcp
```

**Como jogar.** Em **Maker**, escolha uma palavra e clique em *Create Game*; leve o Game ID retornado para a aba **Breaker** e envie um palpite. Pela API, passando pelo proxy:

```bash
curl -s -X POST http://localhost:8080/api/create \
  -H "Content-Type: application/json" -d '{"password":"melancia"}'
# {"game_id":"SSIIep3Z"}

curl -s -X POST http://localhost:8080/api/guess/SSIIep3Z \
  -H "Content-Type: application/json" -d '{"guess":"melancia"}'
# {"result":"Correct"}
```

| Operação | Comando |
| --- | --- |
| Ver logs de um serviço | `docker compose logs -f backend1` |
| Reiniciar um serviço | `docker compose restart web` |
| Parar preservando os dados | `docker compose down` |
| Parar apagando o banco | `docker compose down -v` |

---

## 2. Opções de design

### Serviços

**`db`.** Usei a imagem oficial do Postgres, sem build próprio. O jogo cria a tabela sozinho, com `CREATE TABLE IF NOT EXISTS` no construtor do repositório, então não precisei de migrations nem de script de inicialização.

**`backend1`, `backend2`, `backend3`.** Subi três instâncias para haver o que balancear. Como são idênticas, coloquei a configuração numa âncora YAML (`x-backend`) e cada serviço só faz o merge. Assim mudar ambiente, healthcheck ou versão é uma edição em um lugar só, mesmo existindo três blocos no arquivo.

```yaml
backend2:
  <<: *backend
  pull_policy: never
```

Deixei a seção `build` apenas no `backend1`. Com ela nos três, o `docker compose build` falhava com `image "guess-backend:1.0.0": already exists`, porque terminam juntos e disputam a exportação da mesma tag. Concentrar o build também descreve melhor o que acontece: é uma imagem rodando em três containers.

**`web`.** Fiz um container só acumular as duas funções pedidas, servindo o React e sendo o proxy reverso. É um build multi-stage: compila o frontend no Node 18 e copia o resultado para uma imagem NGINX, junto com o `nginx/default.conf`.

**Servidor de aplicação.** O jogo roda com `flask run`, que é servidor de desenvolvimento. Nos containers troquei por gunicorn com dois workers sync, ou seja, processos e não threads, porque o `PostgresRepository` guarda uma única conexão psycopg2 em `self.conn` e ela não deve ser compartilhada entre threads. Como gunicorn não está no `requirements.txt` do projeto e mexer no fonte é penalizado, criei um arquivo novo em vez de editar o original:

```
# backend/requirements-prod.txt
-r requirements.txt
gunicorn==23.0.0
```

**Ordem de subida.** O `create_app()` conecta no Postgres e faz `raise` se não conseguir, então o backend nasce morto se subir antes do banco. Por isso dei ao `db` um healthcheck com `pg_isready` e fiz os backends dependerem dele com `condition: service_healthy`, não com o `depends_on` simples. Nos backends uso o `/health` do Flask e no NGINX um `wget` no `/healthz`.

**Variáveis de ambiente.** A configuração é lida com `app.config.from_prefixed_env()`, que só enxerga variáveis com prefixo `FLASK_`. Não existe `DATABASE_URL` neste projeto. Dois cuidados que tive: o default de `DB_TYPE` no código é `dynamodb`, então `FLASK_DB_TYPE=postgres` precisa ser explícito, senão a aplicação tenta falar com a AWS; e cada valor passa por `json.loads` antes de ser guardado, então senha puramente numérica chegaria como inteiro, e foi por isso que escolhi uma senha padrão alfanumérica.

### Volumes

O Postgres grava em `/var/lib/postgresql/data`, que montei no volume nomeado `pgdata`. Escolhi volume nomeado em vez de bind mount por dois motivos: o ciclo de vida fica independente dos containers, de modo que `docker compose down` remove tudo sem tocar nos dados; e bind mount de diretório de dados do Postgres no Windows costuma dar problema de permissão. Para apagar é preciso ser explícito, com `down -v`.

Não dei volume a nenhum outro serviço, porque o backend não guarda estado em disco e o NGINX serve arquivos que já vêm dentro da imagem.

### Redes

Usei duas redes bridge em vez de uma: `frontnet`, onde o NGINX fala com os backends, e `backnet`, onde os backends falam com o Postgres. Os backends estão nas duas pontas, o `web` só na `frontnet` e o `db` só na `backnet`. Na prática, o NGINX não tem rota nenhuma até o banco, e o banco não é alcançável de fora do Compose. Só o `web` publica porta no host.

```bash
docker compose exec web getent hosts db        # não resolve
docker compose exec backend1 python -c "import socket; print(socket.gethostbyname('db'))"
# 172.31.0.2
```

### Estratégia de balanceamento de carga

Configurei round-robin entre as três instâncias:

```nginx
upstream guess_backend {
    zone guess_backend 64k;
    server backend1:5000 max_fails=3 fail_timeout=10s;
    server backend2:5000 max_fails=3 fail_timeout=10s;
    server backend3:5000 max_fails=3 fail_timeout=10s;
    keepalive 16;
}
```

**Por que serviços nomeados e não `deploy: replicas`.** O NGINX open source resolve os nomes do bloco `upstream` uma única vez, quando sobe. Com um serviço replicado existiria um nome só, ele escolheria um IP e ficaria nele, e o balanceamento não aconteceria de verdade, apesar de a configuração parecer correta. Declarando os três e listando um a um, o rodízio é real e dá para provar.

**Por que a diretiva `zone`.** Sem ela o estado do round-robin fica privado de cada worker do NGINX, e como cada conexão nova cai num worker diferente, todos escolhem o primeiro da lista. No meu teste, 6 de 6 chamadas foram parar no `backend1`. Com a zona, o contador e a contagem de `max_fails` passam a ficar em memória compartilhada. Refiz o teste e a distribuição ficou 3/3/3.

**Tolerância a falha.** O `max_fails=3 fail_timeout=10s` tira do rodízio, por dez segundos, a instância que acumular três erros. O `proxy_next_upstream` faz o NGINX tentar o próximo servidor quando um falha no meio da requisição, em vez de devolver erro ao navegador.

**Auditoria.** Coloquei o header `X-Upstream-Server` na resposta com o endereço que atendeu, para conseguir conferir o balanceamento com `curl -i`. Num ambiente real eu tiraria, porque expõe IP interno.

### Proxy reverso e o frontend React

Essa foi a parte que mais pesou no desenho. O frontend monta a URL do backend concatenando `process.env.REACT_APP_BACKEND_URL` com a rota, e quem resolve esse fetch é o navegador do jogador, não o container. Um nome interno como `backend1` não existe fora da rede do Docker, e apontar para `localhost:5000` me obrigaria a publicar a porta do Flask no host, o que deixaria o proxy reverso de enfeite e ainda traria CORS para o meio do caminho.

A saída foi construir a imagem com `REACT_APP_BACKEND_URL=/api`. Sendo caminho relativo, o fetch sai para a mesma origem da página, ou seja, para o próprio NGINX:

```nginx
location /api/ { proxy_pass http://guess_backend/; }
location /     { try_files $uri $uri/ /index.html; }
```

A barra no final do `proxy_pass` corta o prefixo: `/api/create` chega no Flask como `/create` e `/api/guess/XYZ` como `/guess/XYZ`. O backend continua sem saber que existe um `/api` na frente dele, e não há requisição cross-origin em momento nenhum. O `try_files` cobre as rotas do React Router, devolvendo o `index.html` para qualquer caminho que não seja um arquivo real.

Vale registrar que o Create React App congela as variáveis `REACT_APP_*` dentro do bundle em tempo de build, então mudar esse valor exige rebuild da imagem `web`. Reiniciar o container não tem efeito.

O `frontend/default.conf` que veio no repositório original continua lá, intocado. Ele serve só o SPA e não tem proxy, portanto não é o arquivo que a imagem usa. A configuração em uso é a de `nginx/default.conf`.

### Duas escolhas que valem registro

Não versionei o `.env`, só o `.env.example`. Para o projeto continuar subindo direto após o clone, deixei todos os valores com padrão no próprio Compose, via `${VAR:-default}`.

Coloquei o `nginx/default.conf` dentro da imagem `web`, então alterar o proxy exige rebuild. Um bind mount tornaria o ajuste instantâneo, mas a imagem deixaria de ser autocontida e passaria a depender de um arquivo do host para funcionar. Preferi a imagem fechada.

---

## 3. Atualização dos serviços

Não escrevi nenhuma versão de imagem dentro do `docker-compose.yml`. Todas estão parametrizadas como `${VAR:-default}`, com o padrão no próprio Compose e a possibilidade de sobrescrever por um `.env` na raiz, criado a partir do `.env.example`. Atualizar qualquer componente é editar uma linha e subir de novo, sem mudança de código.

```env
# .env
PYTHON_TAG=3.12-slim        NODE_TAG=18.17.0-alpine     NGINX_TAG=1.27-alpine
POSTGRES_TAG=16-alpine      BACKEND_TAG=1.0.0           WEB_TAG=1.0.0
APP_PORT=8080
```

| Componente | Variável | Comando |
| --- | --- | --- |
| Banco de dados | `POSTGRES_TAG` | `docker compose up -d db` |
| Backend | `BACKEND_TAG` | `docker compose up -d --build backend1 backend2 backend3` |
| Python do backend | `PYTHON_TAG` | `docker compose up -d --build backend1 backend2 backend3` |
| Frontend ou config do NGINX | `WEB_TAG` | `docker compose up -d --build web` |
| Versão do NGINX | `NGINX_TAG` | `docker compose up -d --build web` |
| Node do build do React | `NODE_TAG` | `docker compose up -d --build web` |
| Porta no host | `APP_PORT` | `docker compose up -d web` |

O Compose percebe que a imagem declarada mudou, recria apenas os containers afetados e deixa os demais no ar. Por exemplo, publicando a versão 1.1.0 do backend:

```bash
# .env:  BACKEND_TAG=1.1.0
docker compose up -d --build backend1 backend2 backend3
```

**Sem indisponibilidade.** Como são três instâncias atrás do balanceador, dá para recriar uma de cada vez, porque o `proxy_next_upstream` desvia as requisições para as outras duas enquanto uma está fora:

```bash
docker compose up -d --build --no-deps backend1
docker compose up -d --no-deps backend2
docker compose up -d --no-deps backend3
```

Testei recriando o `backend2` isolado e as seis chamadas seguintes retornaram 200, com o rodízio continuando nos três.

**Major do Postgres.** De 16 para 17 não basta trocar a tag, porque o formato do diretório de dados muda e o container novo se recusa a subir sobre o volume antigo. Nesse caso é dump e restore:

```bash
docker compose exec -T db pg_dumpall -U guess > backup.sql
docker compose down -v
# edite POSTGRES_TAG no .env
docker compose up -d db
docker compose exec -T db psql -U guess -d guessgame < backup.sql
```

Entre versões minor, de 16.3 para 16.4, basta a tag.

**Mais instâncias.** Adicionar um `backend4` são duas edições: o bloco com `<<: *backend` no Compose e uma linha `server backend4:5000 ...` no `upstream`. Depois rode `docker compose up -d --build web backend4`. O rebuild do `web` é necessário porque a configuração do NGINX vai dentro da imagem.

---

## 4. Resiliência

Deixei todos os serviços com `restart: unless-stopped`. Os testes abaixo eu rodei nesta estrutura.

**Instância fora do ar.** Parei o `backend2` e fiz seis chamadas, todas retornaram 200. O `X-Upstream-Server` de algumas veio com dois endereços, que é o NGINX registrando que tentou o backend derrubado, falhou e seguiu para o próximo da lista:

```
HTTP 200  upstream=172.31.0.3:5000
HTTP 200  upstream=172.31.0.2:5000,     (tentou um, caiu para outro)
HTTP 200  upstream=172.31.0.4:5000
```

**Reinício automático.** Aqui me enganei na primeira tentativa e vale o registro: `docker compose kill` não testa isso. O Docker marca o container como parado manualmente e, de propósito, não o reinicia. Para simular um crash de verdade é preciso derrubar o processo de dentro:

```bash
docker compose exec backend1 python -c "import os, signal; os.kill(1, signal.SIGTERM)"
docker inspect -f '{{.RestartCount}}' $(docker compose ps -aq backend1)
# 1
docker compose ps backend1
# backend1   Up 16 seconds (healthy)
```

**Persistência.** Criei alguns jogos, derrubei tudo com `docker compose down` e subi de novo. O Game ID antigo continuou valendo e os 22 registros seguiam na tabela `game`.

---

## Créditos

O jogo de adivinhação usado neste trabalho é o **[guess_game](https://github.com/fams/guess_game)**, escrito pelo professor **[fams](https://github.com/fams)** como aplicação demo da disciplina.

Todo o código da aplicação, em `backend/` e `frontend/`, é dele e está aqui exatamente como veio do repositório original, sem nenhuma alteração minha. O que escrevi foi a estrutura de containers em volta: os Dockerfiles, a configuração do NGINX e o Docker Compose.
