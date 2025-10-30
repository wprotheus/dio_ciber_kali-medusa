# DIO - Santander - Cibersegurança 2025

## Autor
🔸[wprotheus](https://github.com/wprotheus)

---

### Password spraying/SMB

#### 1. Cenário

- *Contexto*: password spraying = tentar poucas senhas comuns contra muitos usuários (evita lockouts locais).
- *Ferramentas*: Medusa tem módulo ```smbnt``` (SMB/NTLMv1) — útil para ambientes antigos/SMBv1; porém, ambientes modernos usam SMBv2/v3, e Medusa pode não suportar SMBv2 nativamente sem recompilação. Para SMBv2/v3, prefira ```crackmapexec```, ```impacket``` (e.g., ```wmiexec```, ```smbclient```), ```smbmap``` e ```enum4linux```.

#### 2. Enumeração de usuários (exemplo)

- ```enum4linux -U 192.168.56.102``` — lista usuários (dependendo da configuração).
- ```smbclient -L //192.168.56.102 -N``` — listar shares.

#### 3. Password spraying com Medusa (quando aplicável)

```bash
# exemplo que usa smbnt (verifique disponibilidade do módulo)
medusa -h 192.168.56.102 -U users.txt -P spray_passes.txt -M smbnt -t 8 -f
```

*Se Medusa não suportar SMBv2:*

- Use ```crackmapexec smb 192.168.56.102 -u users.txt -p 'Password123'``` (spray simples) — exemplo de alternativa mais moderna.
- Para múltiplas senhas em spray: loop em bash com ```crackmapexec``` ou ```impacket``` scripts.

#### 4. Estratégia de spray

- Escolha poucas senhas por ciclo (ex.: 2–5) para evitar bloqueios/alarme.
- Registre timestamps e IPs onde testou.
- Use delays e rotação de origem se quiser simular atacantes sofisticados (em laboratório somente).




