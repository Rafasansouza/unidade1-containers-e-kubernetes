# Contexto de build: a RAIZ do repositório, não frontend/ (ver docker-compose.yml).
# É o que permite copiar nginx/default.conf no segundo estágio.

ARG NODE_TAG=18.17.0-alpine
ARG NGINX_TAG=1.27-alpine

FROM node:${NODE_TAG} AS build

# Caminho relativo: o fetch sai para a mesma origem da página e o NGINX encaminha.
# O CRA congela esse valor no bundle em tempo de build.
ARG REACT_APP_BACKEND_URL=/api
ENV REACT_APP_BACKEND_URL=${REACT_APP_BACKEND_URL}

# cypress é devDependency e baixa ~200 MB sem necessidade aqui.
# Com CI=true o react-scripts trata warning de lint como erro.
ENV CYPRESS_INSTALL_BINARY=0
ENV CI=false

WORKDIR /app

COPY frontend/package.json frontend/package-lock.json ./
# Sem --omit=dev: o typescript é devDependency e o build precisa dele.
RUN npm ci

COPY frontend/ ./
RUN npm run build


FROM nginx:${NGINX_TAG}

COPY --from=build /app/build /usr/share/nginx/html
COPY nginx/default.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
