# XSS Reflected (Medium) — Laboratório Prático (IMD0105 / UFRN)

**Dupla:** Talisson Oliveira e Thiago Patricio da Silva  
**Disciplina:** Tópicos Especiais Em Tecnologia da Informação IV— Instituto Metrópole Digital (IMD / UFRN)  
**Alvo:** Damn Vulnerable Web Application (DVWA) — `XSS (Reflected)` (Nível **Medium**)

---

## 1. Arquitetura do Ambiente

O laboratório utiliza uma rede virtual isolada (`10.200.0.0/24`) conectando dois nós:
- **`webserver` (`10.200.0.1`):** Contêiner rodando Apache + MySQL com a aplicação vulnerável DVWA (`mysite.com`).
- **`chuck` (`10.200.0.2`):** Estação do atacante de onde partem as requisições HTTP e a exploração via Firefox.

---

## 2. Subir Ambiente na VM do Laboratório (Containernet)

**Opção rápida (clonando direto deste repositório):**
```bash
git clone [https://github.com/TalissonOliveira14/xss-medium-lab.git](https://github.com/TalissonOliveira14/xss-medium-lab.git)
cd xss-medium-lab
sudo docker rm -f mn.webserver mn.chuck; sudo mn -c
sudo python3 xss_medium.py

---

## 3. Subir Ambiente na VM do Laboratório (Containernet)

1. Crie o script da topologia no terminal da VM:

```bash
cat > xss_medium.py << 'EOF'
#!/usr/bin/python
import os
from containernet.net import Containernet
from containernet.cli import CLI
from containernet.term import makeTerm
from mininet.log import info, setLogLevel

def topology():
    DISPLAY_ID = 0
    net = Containernet(ipBase='10.200.0.0/24')
    os.system('sudo xhost +local:docker')
    os.system('export DISPLAY=:{}'.format(DISPLAY_ID))

    s1 = net.addSwitch('s1', failMode="standalone")
    webserver1 = net.addDocker('webserver', dimage="ramonfontes/xss_attack", cpu_shares=20,
                               volumes=['/tmp/.X11-unix:/tmp/.X11-unix:rw'],
                               environment={'DISPLAY':":{}".format(DISPLAY_ID)}, mac='00:00:00:00:00:01')
    chuck1 = net.addDocker('chuck', dimage="ramonfontes/seguranca", cpu_shares=20,
                           volumes=['/tmp/.X11-unix:/tmp/.X11-unix:rw'],
                           environment={'DISPLAY':":{}".format(DISPLAY_ID)}, mac='00:00:00:00:00:02')

    net.addLink(s1, webserver1)
    net.addLink(s1, chuck1)
    net.build()
    s1.start([])

    webserver1.cmd("echo '10.200.0.1 webserver' > /etc/hosts")
    chuck1.cmd("echo '10.200.0.1 mysite.com' > /etc/hosts")
    makeTerm(webserver1, cmd="bash -c './main.sh'")

    CLI(net)
    net.stop()

if __name__ == '__main__':
    setLogLevel('info')
    topology()
EOF
```

2. Execute a topologia:

```bash
sudo python3 xss_medium.py
```

3. No prompt `containernet>`, abra o Firefox a partir da máquina atacante (`chuck`):

```text
chuck firefox http://mysite.com &
```

### Plano B — Execução Direta via Docker Nativo (Fallback)

Caso o Containernet apresente algum erro de ambiente, execute este bloco único:

```bash
sudo docker rm -f webserver chuck 2>/dev/null; sudo docker network rm rede_xss 2>/dev/null; xhost +local:docker
sudo docker network create --subnet=10.200.0.0/24 rede_xss
sudo docker run -dit --name webserver --hostname webserver --network rede_xss --ip 10.200.0.10 --add-host webserver:10.200.0.10 -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw ramonfontes/xss_attack bash -c "./main.sh; bash"
sudo docker run -dit --name chuck --hostname chuck --network rede_xss --ip 10.200.0.20 --add-host mysite.com:10.200.0.10 -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw ramonfontes/seguranca bash
sleep 3 && sudo docker exec -d chuck firefox http://mysite.com
```

---

## 4. Configuração do DVWA no Firefox

1. Acesse `[http://mysite.com](http://mysite.com)` e faça login com **`admin`** / **`password`**.
2. Role até o final da página, clique em **Create / Reset Database** e entre novamente com **`admin`** / **`password`**.
3. No menu lateral esquerdo, clique em **DVWA Security**, altere de *Low* para **Medium** e clique em **Submit**.
4. No menu lateral esquerdo, clique em **XSS (Reflected)**.

---

## 5. Roteiro de Exploração ao Vivo (Payloads)

### Passo 1 — Comportamento Normal
Envie uma entrada comum no campo *What's your name?* para demonstrar a reflexão do parâmetro `GET` (`?name=Talisson`):
```text
Talisson
```

### Passo 2 — Bloqueio do Payload Básico no Nível Medium
Tente injetar a tag `<script>` simples e clique em **Submit**:
```html
<script>alert('XSS')</script>
```
**Resultado observado:** O servidor remove `<script>` e imprime `Hello alert('XSS')` como texto simples, sem disparar o pop-up.

### Passo 3 — Análise da Vulnerabilidade (`View Source`)
Clique em **View Source** no canto inferior direito (`vulnerabilities/xss_r/source/medium.php`):
```php
$name = str_replace( '<script>', '', $_GET[ 'name' ] );
```
**Causa raiz:** Sanitização baseada em *blacklist* ingênua (`str_replace`), que é sensível a maiúsculas/minúsculas (*case-sensitive*), executa apenas uma passagem e bloqueia exclusivamente a string literal `<script>`.

### Passo 4 — Bypass #1 via Tag HTML Alternativa (Formulário)
Feche o *View Source*, insira o vetor abaixo no formulário e clique em **Submit**:
```html
<img src=x onerror=alert('XSS_Medium_Bypass')>
```
**Resultado:** O navegador falha ao carregar `src=x` e dispara imediatamente o evento JavaScript `onerror`.

### Passo 5 — Bypass #2 via Variação de Caixa na URL + Roubo de Sessão
Cole a URL maliciosa diretamente na barra de endereços do Firefox e pressione **Enter**:
```text
http://mysite.com/vulnerabilities/xss_r/?name=<ScRiPt>alert(document.cookie)</ScRiPt>
```
**Resultado:** A alternância entre maiúsculas e minúsculas (`<ScRiPt>`) contorna o `str_replace` e exibe o cookie de sessão (`PHPSESSID`), demonstrando o risco real de **Session Hijacking** caso uma vítima autenticada clique no link.

---

## 6. Mitigação Recomendada (OWASP)

- **Output Encoding:** Substituir filtros manuais de *blacklist* por escapamento contextual no servidor usando `htmlspecialchars($_GET['name'], ENT_QUOTES, 'UTF-8')`.
- **Proteção de Sessão:** Configurar a flag **`HttpOnly`** no cookie `PHPSESSID` para impedir leitura via `document.cookie`.
- **Content Security Policy (CSP):** Restringir a execução de scripts *inline* por meio de cabeçalhos HTTP `Content-Security-Policy`.

---

## 7. Encerramento do Laboratório

- **No prompt `containernet>`:**
  ```text
  exit
  ```
- **Caso tenha utilizado o Plano B (Docker nativo):**
  ```bash
  sudo docker rm -f webserver chuck && sudo docker network rm rede_xss
  ```
