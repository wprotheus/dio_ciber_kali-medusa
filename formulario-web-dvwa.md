# DIO - Santander - Cibersegurança 2025

## Autor
🔸[wprotheus](https://github.com/wprotheus)

---

### Automatizar tentativas em formulário web (DVWA)

#### 1. Cenário

- Observação técnica: Medusa possui módulos ```http``` e ```web-form``` para atacar autenticação HTTP/basic e alguns formulários; contudo, web forms complexos (tokens CSRF, cookies, JS dinâmico) podem requerer ferramentas complementares (Burp Suite, wfuzz, hydra, scripts com ```requests```/```mechanize```). Use Medusa para formulários simples ou como prova de conceito.

#### 2. Preparação (DVWA)

- No DVWA, ajuste ```Security``` para ```low``` (para fins educacionais).
- Identifique endpoint e parâmetros do formulário (ex.: ```/dvwa/login.php```, params ```username```/```password```).

#### 3. Wordlists (exemplo)

```web_users.txt```
```bash
admin
user
test
msfadmin
```

```web_pass.txt```
```bash
password
123456
admin
msfadmin
```

### 4. Exemplo Medusa (web-form)

```bash
# Exemplo genérico — adapte para seu form endpoint/params
medusa -h 192.168.56.103 -U web_users.txt -P web_pass.txt -M web-form \
  -m FORM:username:password:/dvwa/login.php:POST:'login=Login' \
  -t 8 -f
```

*Notas*:
- Sintaxe ```-m FORM:...``` varia entre versões. Ver ```medusa -M web-form -h``` para parâmetros exatos.
- Para formulários com CSRF/JS, automatize via Burp (Intruder) ou script Python usando ```requests``` e manter sessão/cookies.

#### 5. Alternativa (falha Medusa)

- Use ```hydra``` (tem suporte robusto para formulários web) ou Burp Suite Intruder.
- Para automação personalizada, um script Python que:
  - Obtém CSRF token;
  - Envia POST com sessão (cookies);
  - Testa credenciais sequencialmente/paralelamente.
