FROM golang:1.27-trixie AS backend_builder

WORKDIR /usr/src/app

COPY faucet-backend/ /usr/src/app

RUN go build .

FROM node:26-trixie

ENV COREPACK_HOME=/opt/corepack \
    COREPACK_ENABLE_DOWNLOAD_PROMPT=0
RUN npm install --global corepack@0.37.0 && corepack enable

WORKDIR /oasis/frontend

COPY faucet-frontend/ /oasis/frontend

RUN corepack install && yarn install --immutable

COPY deploy/frontend-serve.sh /oasis/bin/frontend-serve.sh
COPY --from=backend_builder /usr/src/app/faucet-backend /oasis/bin/faucet-backend
