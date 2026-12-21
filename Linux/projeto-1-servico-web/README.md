# Projeto 1 — Serviço web em Linux

[← Voltar para Linux](../) · [Sistemas Operacionais](../../) · [Perfil de Jardel Luiz](https://github.com/jardelluizoficial)

[Acesso pela rede](#rede) · [Ver o teste de queda](#falha) · [7 capturas](imagens/)

**Como descobrir por que uma página parou de responder?** Publiquei um `index.html` em uma VM Ubuntu, acessei a página pelo Windows e interrompi o processo Python de propósito. A regra do firewall continuou ativa, mas a porta ficou sem um processo em escuta.

| Cenário | Onde testei | Resultado |
| --- | --- | --- |
| Acesso local | Ubuntu → `127.0.0.1:8080` | `GET /` retornou **200 OK** |
| Acesso pela rede | Windows → `192.168.15.5:8080` | **TCP conectado** e **HTTP 200** com o HTML da página |
| Python interrompido | Ubuntu → `192.168.15.5:8080` | **Sem escuta** na porta e erro 7 do `curl` |
| Python reiniciado | Ubuntu → `192.168.15.5:8080` | `HEAD /` retornou **200 OK** |

## Caminho da requisição

```mermaid
flowchart TD
    A["Windows · PowerShell · 192.168.15.3"] -->|"TCP para 192.168.15.5:8080"| B["Ubuntu · UFW permite a origem 192.168.15.0/24"]
    B --> C["Socket em escuta · 192.168.15.5:8080"]
    C --> D["Python · http.server"]
    D -->|"GET /"| E["index.html"]
    E -->|"HTTP 200 OK e conteúdo da página"| A
```

O Windows escolheu uma porta de origem temporária. A **8080** foi a porta de destino que escolhi para o laboratório. A administração da VM usou SSH na porta **22**.

## 1. Preparação do Ubuntu

Usei **Ubuntu Server 26.04.1 LTS** no VirtualBox e **Python 3.14.4**. Antes de alterar o firewall, conferi a configuração da VM.

| Comando | O que conferi |
| --- | --- |
| `ip -br addr` | Interfaces e endereço IPv4 da VM |
| `ip route` | Rotas disponíveis e gateway |
| `systemctl is-active ssh` | Serviço SSH ativo |
| `sudo ss -tulpn` | Portas em escuta e processos associados |

O UFW estava inativo. Antes de ativá-lo, permiti SSH a partir de `192.168.15.0/24` e defini a política padrão de negar conexões de entrada. Abri outra sessão SSH para confirmar que o acesso administrativo continuava funcionando.

Com `sudo ufw status verbose`, confirmei que o UFW estava ativo. Nesse momento, a única entrada permitida era `22/tcp` para toda a sub-rede local, inclusive outros computadores além do meu.

![UFW ativo com política de entrada deny e exceção para SSH pela rede local](imagens/02-ufw-antes-da-rede.png)

Também adicionei `cloudadmin` ao grupo `sudo`. O comando `sudo whoami` retornou `root`. Em um arquivo de teste separado do site, usei `chmod 640` e conferi o resultado com `ls -l`. Em `-rw-r-----`, o dono pode ler e escrever, o grupo pode ler e os demais usuários ficam sem acesso.

## 2. Teste local

No primeiro terminal do Ubuntu, iniciei o servidor na pasta que contém o `index.html`.

```bash
cd ~/cloudops-lab/site
python3 -m http.server 8080 --bind 127.0.0.1
```

O servidor ficou em primeiro plano. Mantive esse terminal aberto e usei outra sessão para testar a página e localizar o processo.

```bash
curl -i http://127.0.0.1:8080/
sudo ss -tulpn
```

O `curl` recebeu `HTTP/1.0 200 OK` e o log registrou `GET /` com código `200`. Na linha destacada, o estado `LISTEN` mostra que o processo `python3` aguardava conexões em **127.0.0.1:8080**.

![Linha do ss destacando o Python em escuta no endereço de loopback](imagens/01-listener-local.png)

O endereço `127.0.0.1` aponta para a própria máquina. Mesmo que o UFW permitisse a porta, o Windows não conseguiria acessar esse processo pelo IP da VM enquanto ele escutasse apenas no endereço local.

<a id="rede"></a>
## 3. Acesso pelo Windows

Fiz duas alterações no Ubuntu. Permiti a entrada em `8080/tcp` no UFW somente para a origem `192.168.15.0/24`. Depois, encerrei o servidor local com `Ctrl+C` e iniciei o Python no endereço da interface de rede.

```bash
cd ~/cloudops-lab/site
python3 -m http.server 8080 --bind 192.168.15.5
```

No **PowerShell do Windows**, separei o teste de conexão do teste da página.

```powershell
Test-NetConnection 192.168.15.5 -Port 8080
Invoke-WebRequest -UseBasicParsing -Uri http://192.168.15.5:8080/
```

| Pergunta | Evidência | Interpretação |
| --- | --- | --- |
| A conexão chegou à porta? | `TcpTestSucceeded: True` | O Windows conseguiu estabelecer uma conexão TCP com a VM. |
| O serviço entregou a página esperada? | `StatusCode: 200` e `<title>CloudOps Lab</title>` | O servidor respondeu em HTTP e entregou o HTML do laboratório. |

![PowerShell mostra a origem 192.168.15.3, o destino 192.168.15.5, a porta 8080 e o HTML recebido](imagens/03-acesso-rede.png)

Alguns acentos aparecem incorretos na saída do PowerShell. O código 200 confirma o sucesso da requisição, mas não garante a exibição correta dos caracteres.

<a id="falha"></a>
## 4. Teste de queda e recuperação do servidor HTTP

**A VM continuou ligada. O que parou foi o servidor HTTP.** A sessão SSH permaneceu disponível para investigar o problema pelo terminal.

| Antes da queda | Durante a falha | Depois do reinício |
| --- | --- | --- |
| [Windows recebeu o HTML](imagens/03-acesso-rede.png) | [Porta sem escuta e erro 7](imagens/04-servico-indisponivel.png) | [Ubuntu recebeu HTTP 200](imagens/06-validacao-http.png) |

### 4.1 · Interrupção do processo

Interrompi o Python com `Ctrl+C` e mantive as regras do UFW. Na própria VM, consultei a porta e repeti a requisição pelo endereço de rede.

```bash
sudo ss -tulpn 'sport = :8080'
curl --fail --silent --show-error --connect-timeout 3 http://192.168.15.5:8080/
```

![O ss retorna apenas o cabeçalho e o curl informa que não conseguiu conectar](imagens/04-servico-indisponivel.png)

```text
curl: (7) Failed to connect to 192.168.15.5 port 8080 after 0 ms: Could not connect to server
```

### 4.2 · Como identifiquei a causa

O `curl` retornou `Could not connect to server`. Sozinha, essa mensagem não identifica a causa. O `ss` trouxe a evidência decisiva ao retornar apenas o cabeçalho, sem processo em escuta na porta 8080. Como eu havia encerrado o Python, a correção era iniciar o serviço novamente.

### 4.3 · Reinício e validação

No terminal do servidor, voltei à pasta do site e executei o mesmo comando usado para o acesso pela rede.

```bash
cd ~/cloudops-lab/site
python3 -m http.server 8080 --bind 192.168.15.5
```

Em outra sessão do Ubuntu, solicitei apenas os cabeçalhos da resposta com `-I` maiúsculo.

```bash
curl -I http://192.168.15.5:8080/
```

**Terminal 1 — O Python voltou a escutar em `192.168.15.5:8080`**

![Servidor reiniciado e registro da requisição HEAD](imagens/05-reinicio-python.png)

**Terminal 2 — O Ubuntu recebeu `HTTP/1.0 200 OK`**

![Resposta do curl após o reinício do processo Python](imagens/06-validacao-http.png)

Às **18:13:07 GMT**, o servidor registrou `HEAD / HTTP/1.1` com código `200`. O cliente recebeu `HTTP/1.0 200 OK`, `Content-Type: text/html` e `Content-Length: 208`. O método `HEAD` consulta os cabeçalhos sem baixar o corpo da página.

**Resultado.** Confirmei a recuperação HTTP na VM. O teste remoto do Windows foi feito antes da interrupção. Para confirmar também o caminho completo após o reinício, faltaria repetir os dois comandos do PowerShell.

<a id="evidencias"></a>
## 5. Conferência final

![Conferência do socket em 192.168.15.5:8080, das regras do UFW e da branch de evidências](imagens/07-estado-final.png)

Na saída de `sudo ss -tulpn`, o Python aparece em `192.168.15.5:8080`. O comando `sudo ufw status numbered` mostra as portas `22/tcp` e `8080/tcp` permitidas para `192.168.15.0/24`. A captura também registra o envio das primeiras evidências na branch `docs/projeto-1-evidencias` do [PR original](https://github.com/jardelluizoficial/sistemas-operacionais/pull/1).

## Como eu investigaria uma nova falha

| Observação | Próxima verificação |
| --- | --- |
| A porta 8080 não aparece no `ss` | Conferir se o processo iniciou e se está usando a porta esperada. |
| O Python escuta apenas em `127.0.0.1` | Conferir o endereço definido em `--bind`. |
| A VM responde pelo IP de rede, mas o TCP falha no Windows | Conferir IP de destino, rota, origem do cliente e regras do UFW. |
| O TCP conecta, mas a página esperada não aparece | Examinar o código HTTP, o log do Python e a pasta que contém o `index.html`. |

## O que aprendi

Uma regra de firewall pode permitir uma conexão mesmo quando não existe aplicação escutando na porta. Para investigar uma falha semelhante em uma instância EC2, eu verificaria o processo e o endereço de escuta, testaria o HTTP na própria instância e compararia o resultado com o teste do cliente. Se só o acesso remoto falhasse, revisaria o firewall do sistema, as regras do grupo de segurança e as rotas da rede.

> O servidor `http.server` foi usado apenas para estudo em rede local. Ele não é indicado para produção.

---

[← Voltar para Linux](../) · [Sistemas Operacionais](../../) · [Perfil de Jardel Luiz](https://github.com/jardelluizoficial) · [↑ Topo](#projeto-1--serviço-web-em-linux)
