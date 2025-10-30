# DIO - Santander - Cibersegurança 2025

## Autor
🔸[wprotheus](https://github.com/wprotheus)

---

### Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger

Atividade executada seguindo as orientações contidas nos vídeos e descrições do desafio pulicados na [Descrição do Desafio](https://web.dio.me/project/criando-um-ataque-de-brute-force-de-senhas-com-medusa-e-kali-linux/learning/6f6c8bd8-cf1e-4f83-9cc4-b3dedc375b96).
<small><sup>Obs.: O link acima somente é acessado através de uma conta na plataforma DIO.</sup></small>

---

### Entendendo o Desafio

> *Agora é a sua hora de brilhar e construir um perfil de destaque na DIO!* Explore todos os conceitos abordados até aqui, aplique os conhecimentos adquiridos nas aulas e *documente sua experiência para demonstrar sua compreensão dos temas discutidos.*
  
### Descrição do Desafio

> Implementar, documentar e compartilhar um projeto prático utilizando *Kali Linux* e a ferramenta *Medusa*, em conjunto com ambientes vulneráveis (por exemplo, *Metasploitable 2* e *DVWA*), para simular cenários de ataque de força bruta e exercitar medidas de prevenção.

> - *Configurar o ambiente*: duas VMs (Kali Linux e Metasploitable 2) no VirtualBox, com rede interna (host-only).

> - *Executar ataques simulados*: força bruta em *FTP*, automação de tentativas em *formulário web (DVWA)* e *password spraying* em *SMB* com enumeração de usuários.

> - *Documentar os testes*: wordlists simples, comandos utilizados, validação de acessos e recomendações de mitigação.
>
> ⚠️ *Atenção: Este desafio é flexível!* Você pode seguir os cenários propostos (FTP, DVWA, SMB) *ou* adaptar à sua realidade: experimentar outras ferramentas, criar novas wordlists, explorar módulos/serviços diferentes, ou apenas *documentar em detalhes* o que aprendeu, com estudos, reflexões e exemplos de código. O mais importante é demonstrar seu entendimento e compartilhar sua jornada de aprendizado!
  
> ### Objetivos de Aprendizagem  
  
> *Ao concluir este desafio, você será capaz de:*

> - Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB);
> - Utilizar o *Kali Linux* e o *Medusa* para auditoria de segurança em ambiente controlado;
> - Documentar processos técnicos de forma clara e estruturada;
> - Reconhecer vulnerabilidades comuns e propor medidas de mitigação;
> - Utilizar o GitHub como portfólio técnico para compartilhar documentação e evidências.
  
> ### Entrega do Desafio

> *Para concluir este desafio, você deverá:*

> 1. *Assistir a todas as vídeo-aulas*
> Não pule nenhuma etapa! As aulas contêm informações essenciais para o sucesso do seu projeto.  
> 2. *Criar um repositório público no GitHub contendo:* 
> Um arquivo ```README.md``` detalhado;
> Quaisquer arquivos adicionais relevantes (wordlists, scripts, configurações);
> Opcionalmente, capturas de tela organizadas em uma pasta ```/images```.  
> 3. *Enviar o link do seu repositório* e uma breve descrição clicando no botão “Entregar Projeto”.
>
> ### Descrição em Informações

>Neste desafio você vai utilizar um Kali Linux Bootável e fazer um experimento de quebra de senhas com Medusa.

> ***Segurança da Informação | Linux***

>---

### 1. Descrição do Desafio

 Laboratório com 2 VMs (Kali Linux e Metasploitable 2 — opcionalmente DVWA em outra VM) conectadas em rede isolada (host-only / internal) para simular ataques:
- Força bruta em FTP com Medusa.
- Automação de tentativas em formulário web (DVWA) — usando Medusa quando possível; caso contrário, complementar com outras ferramentas.
- Password spraying / enumeração de usuários via SMB (explorar Medusa `smbnt` e alternativas quando necessário).

Este projeto foca em **aprendizado controlado**, documentação reprodutível e recomendações práticas de mitigação.

---

### 2. Objetivos de Aprendizagem

Ao concluir este projeto você deverá ser capaz de:

- Compreender e reproduzir ataques de força bruta em protocolos FTP, HTTP (formulários) e SMB.
- Utilizar o Kali Linux e o Medusa como ferramentas de auditoria em ambiente controlado.
- Documentar e evidenciar testes (com logs, screenshots e outputs).
- Propor e justificar medidas de mitigação (defesas técnicas e operacionais).
- Publicar um repositório GitHub com instruções e evidências.

---

### 3. Avisos Legais e Éticos

- Execute *somente* em VMs locais ou infra autorizada.
- Documente consentimento quando trabalhar em ambientes de terceiros.
- Remova/retire credenciais e dados sensíveis antes de publicar no GitHub.

---

### 4. Pré-requisitos

- Host com suporte a VirtualBox (ou VMware).
- Imagens ISO/OVA:
    - Kali Linux (última versão disponível para seu ambiente).
    - Metasploitable 2 (ou 3) — imagem vulnerável para laboratório.
    - (Opcional) DVWA (pode ser instalado no Metasploitable 2 ou em container separado).
- VirtualBox — criar duas VMs com interface **Host-Only** (isolamento).
- No Kali: `medusa` instalado (`apt install medusa`) e utilitários (netcat, smbclient, enum4linux, crackmapexec opcional).
- No Metasploitable/DVWA: FTP (vsftpd) ativo, web app DVWA ativo, SMB (Samba) ativo.


Referência: Medusa é um brute-forcer modular que suporta vários protocolos (FTP, SSH, HTTP, web-form, SMB via módulo `smbnt`, etc.). :contentReference[oaicite:0]{index=0}

---

### 5. Topologia de rede (sugestão)

- Host machine (sua máquina).
- VirtualBox host-only network (ex.: `vboxnet0`) — garante isolamento local.
- VM Kali: IP `192.168.56.101`
- VM Metasploitable: IP `192.168.56.102`
- (Opcional) VM DVWA: `192.168.56.103`

Configurar rota/Firewall do host para garantir que VMs não tenham acesso direto à internet (opcional) — reforça o ambiente controlado.

---

### 6. Passo a passo: levantar VMs e rede (resumo)

1. No VirtualBox → Criar `Host-Only Network` (Settings → Network → Host-Only).
2. Importar/instalar Metasploitable 2 (OVA) e Kali Linux.
3. Configurar adaptadores de rede para ambas as VMs:
    - Adapter 1: Host-only (vboxnet0).
    - Adapter 2: (NAT) — opcional somente para atualizações (desligue para testes isolados).
4. Iniciar VMs e garantir conectividade:
    - No Kali: `ping 192.168.56.102`
    - No Metasploitable: `ifconfig`/`ip addr` para verificar IP.

---

### 7. Instalação / verificação do Medusa (Kali)

```bash
# Atualizar e instalar (Kali)
sudo apt update && sudo apt install -y medusa
# Verificar módulos disponíveis
medusa -d
# Exibir help para um módulo (ex.: ftp)
medusa -M ftp -h
```

---

### 8. Wordlists e geração simples

- Para testes rápidos, crie wordlists pequenas (como no exemplo).
- Para testes mais avançados, use ```SecLists``` (recomendo baixar para inclusão no repositório) — mas, ao publicar, não inclua listas enormes sem revisão.
- Exemplo rápido de wordlist combinatória (bash):

```bash
# gerar senhas simples combinando base + números
for base in admin user test msfadmin; do
echo "${base}123"
echo "${base}2025"
echo "${base}!"
done > small_passlist.txt
```

---

### 9. Cenários utilizados nos laboratórios

#### 9.1 [Força bruta FTP (Medusa)](./forca-bruta-ftp-medusa.md)
#### 9.2 [Automatizar tentativas em formulário web (DVWA)](./formulario-web-dvwa.md)
#### 9.3 [Password spraying/SMB](./password-spraying-smb.md)

---

### 10. Coleta de evidências e documentação

- Saída de comandos (tee results/ftp_medusa.txt).
- Screenshots com scrot (no Kali) ou pelo host.
- pcap (opcional) via tcpdump:
```bash
sudo tcpdump -i eth0 host 192.168.56.102 -w results/ftp_traffic.pcap
```

---

### 11. Recomendações de Mitigação (práticas e técnicas)

*Técnicas:*

- Bloqueio e políticas de lockout inteligente — bloquear depois de N tentativas, alertar SOC.
- MFA (multi-factor authentication) — reduz drasticamente sucesso de brute force.
- Rate-limiting e WAF para formulários web; proteja endpoints contra automação.
- Passwords fortes e password managers; banir senhas fracas comuns.
- Monitoramento e logging centralizado (SIEM) com regras para detectar padrões de brute force (picos de falhas autênticas, distribuição de usernames).
- Desativar serviços não necessários (por ex., FTP ou SMBv1) e usar TLS/FTPS ou SFTP quando possível.
- Account discovery protection — evitar respostas que exponham existência de usuário (use mensagens genéricas).

*Operacionais:*

- Treinamento contínuo para equipe (phishing + boas práticas de senha).
- Revisões periódicas de políticas de bloqueio para balancear usabilidade e segurança.
- Testes de pentest regulares para validar eficácia das contramedidas.
- Referências gerais sobre mitigação e best practices de brute-force.

---

### 12. Referências:

- [Medusa man page / documentação](https://www.mankier.com/1/medusa?utm_source=chatgpt.com)
- [Artigo tutorial: "How to use Medusa..."](https://www.freecodecamp.org/news/how-to-use-medusa-for-fast-multi-protocol-brute-force-attacks-security-tutorial/?utm_source=chatgpt.com)
- [Debian package docs (módulo smbnt referência)](https://sources.debian.org/src/medusa/2.2-4/doc/medusa.html/?utm_source=chatgpt.com)
- [Kali tools page (Medusa overview)](https://www.kali.org/tools/medusa/?utm_source=chatgpt.com)
- [HTB Academy / Broken Authentication material (contexto pedagógico)](https://academy.hackthebox.com/course/preview/login-brute-forcing?utm_source=chatgpt.com)

---

#### Obs.:
- **Utilização de AI para a elaboração desse tutorial e dos anexos que o compõe.**

