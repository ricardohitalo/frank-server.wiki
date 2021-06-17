# Instalação do Docker Compose

Primeiro, confirme a versão mais recente disponível na [página de releases](https://github.com/docker/compose/releases). No momento a versão estável mais atual é a 1.29.2.

O seguinte comando irá baixar e instalar a release _1.29.2_ e alvar o arquivo executável em _usr/local/bin/docker-compose_, que permitira acesso global ao software usando o com camndo _docker-compose_:
```bash
# curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
A seguir, defina as permissões para que o comando _docker-compose_ seja executável:
```bash
# chmod +x /usr/local/bin/docker-compose
```

Verifique se a instalação foi bem-sucedida com o seguinte comando:
```bash
# docker-compose -- version
```

O resultado será parecido com o seguinte:
```bash
docker-compose version 1.29.2, build 5becea4c
```

## Configurando um arquivo docker-compose.yml

