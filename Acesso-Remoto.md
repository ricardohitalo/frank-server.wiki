<div align="center">
    <h1>Acesso Remoto</h1>
</div>

#### Configurando netplan

Acesse o arquivo com o seguinte comando:
```bash
# nano /etc//netpan/00-instaler-config.yaml
```

O arquivo deve conter as seguintes informações:
```nano
#This is the network config written by 'subiquity'
network:
  ethernets:
    enp0s3:
      dhcp4: true
  version: 2
```

Após salvar o arquivo aplique as alterações com o seguinte comando:
```bash
# netplan apply
```

## SSH

Para configurar o serviço de SSH, acesse o arquivo de configurações localizado no seguinte diretório:
```bash
# nano /etc/ssh/sshd_config
```

Descomente a linha:
```nano
#Port 22
```
Obs: *Caso queira mais segurança altere a porta padrão "22" para outra como por exemplo "222", a alteração não é obrigatória.*

### Restringindo acesso ao servidor por ip

Acesse o arquivo e defina os acessos a serem negados:
```bash
# nano /etc/hosts.deny
```

Crie uma nova linha com as seguintes informações:
```nano
sshd: ALL 
```
Isso bloqueara todos os acessos remotos, exceto pelos que forem permitidos no seguinte arquivo:
```bash
# nano /etc/hosts.allow 
```
Crie uma nova linha:
```nano
sshd: (ip ao qual quer permitir acesso remoto)
```

Após terminar de configurar reinicie o serviço com o seguinte comando:
```bash
# /etc/init.d/ssh restart
```

Para fazer o acesso remoto use o seguinte comando no computador ao qual foi permitido acesso:
```bash
# ssh usuario@ip_do_servidor -p porta_configurada_no_ssh
```