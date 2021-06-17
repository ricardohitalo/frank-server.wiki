# Docker

## Pré-requisitos

Antes de começar, instale os pacotes para permitir ao APT usar pacotes pelo HTTPS:
```bash
# apt install apt-transport-https ca-certificates curl software-properties-common
```

A seguir o comando para adicionar a chave GPG para o repositório oficial do Docker:
```bash
# apt install apt-transport-https ca-certificates curl software-properties-common
```

Adicionando o repositório Docker as fontes do APT:
```bash
# add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```

Em seguida, atualize a lista de pacotes com os pacotes Docker recém adicionados:
```bash
# apt update
```

Certifique-se de que o repositório a ser instalado será p Docker ao invés do repositório padrão do Ubuntu:
```bash
# apt-cache policy docker-ce
```

O resultado será algo assim, o número da versão pode variar:
```nano
docker-ce:
  Installed: (none)
  Candidate: 5:20.10.7~3-0~ubuntu-focal
  Version table:
     5:20.10.7~3-0~ubuntu-focal 500
```
Observe que o docker-ce não está instalado, mas o candidato à instalação é do repositório do Docker para o Ubuntu-focal 20.04.

## Instalação do Docker

Comando para instalação do Docker:
```bash
# pat install docker-ce
```

O Docker já deve estar instalado, o daemon iniciado e habilidado para iniciar com o boot.
Verifique se está funcionando com o seguinte comando:
```bash
# systemctl status docker
```

O resultado será similar ao que será mostrado a seguir, mostrando que o serviço esta ativo e funcionando:
```bash
● docker.service - Docker Application Container Engine
     Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset:>
     Active: active (running) since Wed 2021-06-16 23:03:01 UTC; 6min ago
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 3754 (dockerd)
      Tasks: 8
     Memory: 40.9M
     CGroup: /system.slice/docker.service
             └─3754 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/conta>

Jun 16 23:02:56 frank dockerd[3754]: time="2021-06-16T23:02:56.304408762Z" level>
```

## Configurando o comandos Docker para usar sem ser usuário _root_

Por padrão, os comandos do Docker só podem ser usados pelo usuário _root_ ou pelo usuário no grupo _doocker_, o qual é criado automaticamente no processo de instalação do Docker.
Se o usuário executar o comando docker sem o prefixar com o sudo ou não estando no grupo _docker_, o seguinte resultado sera exibido:
```bash
docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.
See 'docker run --help'.
```
Use o seguinte comando para adicionar um nome de usuário no grupo docker:
```bash
# usermod -aG docker ${USER}
```

Para inscrever o novo membro ao grupo é necessário deslogar e logar novamente no server, ou usar o seguinte comando:
```bash
$ su - ${USER}
```

Confirme que seu usuário está adicionado ao grupo _docker_ com o seguinte comando:
```bash
$ id - ${USER}
```

```bash
sammy sudo docker
```

Para adicionar um usuário ao grupo _docker_ com o qual você não esta logado, declare o nome do usuário explicitamente usando o seguinte comando:
```bash
$ sudo usermod -aG docker username
```