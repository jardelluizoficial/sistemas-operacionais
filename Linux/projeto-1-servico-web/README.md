# Projeto 1 — Serviço web em Linux

## Objetivo
Subir um serviço HTTP simples no Ubuntu e praticar diagnóstico de processo,
porta, resposta HTTP e acesso pela rede.

## Ambiente
- Ubuntu Server 26.04.1 LTS em VM no VirtualBox
- Python 3.14.4
- Administração via SSH

## Etapa 1 — Serviço local
O servidor foi iniciado na pasta `site` com:

`python3 -m http.server 8080 --bind 127.0.0.1`

O teste com `curl -i http://127.0.0.1:8080/` retornou `HTTP/1.0 200 OK`.
O log registrou `GET /` com resposta `200`.
O comando `sudo ss -tulpn` mostrou o Python escutando em
`127.0.0.1:8080`.

![Python escutando localmente em 127.0.0.1:8080](imagens/01-listener-local.png)

## Conclusão
O serviço respondeu dentro da própria VM. Como escutava em `127.0.0.1`,
ainda não estava disponível pela interface de rede para outros computadores.

## Próxima etapa
Testar acesso pela rede local e configurar o UFW com uma regra restrita.

## Etapa 2 — Acesso pela rede

O serviço passou de `127.0.0.1:8080` para o endereço IPv4 da VM:
`192.168.15.5:8080`.

O UFW passou a permitir TCP/8080 somente da sub-rede local
`192.168.15.0/24`.

O teste do PowerShell confirmou:

- `TcpTestSucceeded: True`
- `StatusCode: 200`

![Acesso ao serviço pela rede local](imagens/03-acesso-rede.png)

### Conclusão
O teste confirmou conectividade TCP e uma resposta HTTP válida pela rede
local. Isso separou o funcionamento da aplicação do caminho de rede e do
firewall.

## Segurança
Este servidor Python é somente para laboratório, não para produção.
Não registrar senhas, chaves ou tokens.

---

[← Voltar a Linux](../) · [← Voltar ao Perfil de Jardel Luiz](https://github.com/jardelluizoficial)
