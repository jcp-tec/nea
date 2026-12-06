# Publicação no VPS

A landing page é executada em um projeto Docker Compose independente, em
`/docker/lp-ninaentreamigas`. O compose não publica portas no host: o Traefik
encaminha o domínio ao Nginx pela rede Docker compartilhada.

## Configuração necessária no repositório `jcp-tec/nea`

Em **Settings → Secrets and variables → Actions**, cadastre:

- Secret `VPS_HOST`: IPv4 público confirmado ou hostname SSH do VPS.
- Secret `VPS_SSH_KEY`: chave privada de deploy autorizada no VPS.
- Variable `TRAEFIK_NETWORK`: nome exato da rede Docker compartilhada com o Traefik.
- Variable `VPS_DEPLOY_ENABLED`: `true`, somente depois de confirmar os itens acima e configurar o DNS.

O workflow `Deploy landing page to Hostinger VPS` roda em pushes na `main`, mas
fica ignorado até `VPS_DEPLOY_ENABLED` ser definido como `true`. Também pode ser
executado manualmente em **Actions** após essa configuração.

O container usa o resolvedor TLS `letsencrypt` e o entrypoint `websecure`,
conforme a configuração existente do Traefik descrita no plano. O arquivo
`deploy/compose.yml` exige `TRAEFIK_NETWORK`; ele não cria nem modifica a rede.

## DNS e TLS

Depois de confirmar o IPv4 do VPS, configure na zona Cloudflare um registro A
`lp` apontando para esse endereço e com o proxy ativado. Não altere os demais
registros. Use **Full (strict)** quando o Traefik estiver apresentando um
certificado válido para `lp.ninaentreamigas.com.br`.

O workflow envia somente `index.html` e os dois arquivos de implantação ao
diretório isolado e executa `docker compose up` nesse projeto. Ele não acessa
nem reconstrói `/docker/jcp-site`.
