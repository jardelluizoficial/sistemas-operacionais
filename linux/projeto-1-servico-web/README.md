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

## Conclusão
O serviço respondeu dentro da própria VM. Como escutava em `127.0.0.1`,
ainda não estava disponível pela interface de rede para outros computadores.

## Próxima etapa
Testar acesso pela rede local e configurar o UFW com uma regra restrita.

## Segurança
Este servidor Python é somente para laboratório, não para produção.
Não registrar senhas, chaves ou tokens.

**Por enquanto, esse é o registro completo do que fizemos.** Os prints vêm quando repetirmos os testes, para capturar as saídas com a documentação já organizada.
