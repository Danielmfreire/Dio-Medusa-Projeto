# Auditoria de Segurança: Ataques de Força Bruta com Medusa

Estudo técnico e documentação conceitual desenvolvidos como parte do desafio da **DIO (Digital Innovation One)**, com foco em ataques contra credenciais, funcionamento da ferramenta **Medusa** e medidas práticas de prevenção em serviços de rede e aplicações web.

> **Aviso Educacional:** Este repositório possui caráter estritamente teórico e educacional. Nenhum teste de invasão ou tentativa real de autenticação foi executado fora de escopo; os comandos e cenários apresentados servem exclusivamente para estudo e compreensão defensiva.

---

## Sobre o Projeto

* **Modalidade:** Estudo teórico e documentação técnica.
* **Ambiente de referência:** Kali Linux, Medusa, Metasploitable 2 (FTP e SMB) e DVWA.
* **Foco:** Compreender vetores de ataque a credenciais, identificar vulnerabilidades comuns de autenticação e propor estratégias de mitigação e monitoramento.

---

## Objetivos de Aprendizagem

* Compreender o funcionamento de ataques de força bruta, dicionário, *password spraying* e *credential stuffing*.
* Conhecer a proposta e a estrutura básica da ferramenta **Medusa** no Kali Linux.
* Analisar riscos em serviços **FTP**, **SMB** e **formulários web (DVWA)**.
* Entender o papel das **wordlists** em auditorias autorizadas.
* Relacionar boas práticas de *hardening*, autenticação forte e monitoramento de logs (*Blue Team*).

---

## 1. Principais Tipos de Ataques a Credenciais

* **Força Bruta (*Brute Force*):** tenta sistematicamente diversas combinações de caracteres até encontrar a credencial correta.
* **Ataque de Dicionário:** utiliza listas prontas (*wordlists*) com senhas comuns, previsíveis ou já conhecidas em vazamentos.
* **Password Spraying:** testa **uma mesma senha comum** em **várias contas** antes de tentar outra senha, reduzindo a chance de disparar bloqueios de conta (*account lockout*) e dificultando a detecção simples.
* **Credential Stuffing:** reutiliza pares de `usuário:senha` vazados em outros serviços, explorando a prática de reutilização de senhas.

---

## 2. Ferramentas do Ecossistema Kali Linux

O **Kali Linux** reúne utilitários voltados para auditoria e análise de segurança. Entre as ferramentas abordadas no estudo estão:

| Ferramenta | Finalidade Principal |
| :--- | :--- |
| **Medusa** | Testes paralelos e modulares de autenticação em serviços de rede (FTP, SMB, SSH, HTTP). |
| **Hydra** | Automação flexível de tentativas de login em múltiplos protocolos e formulários web. |
| **Ncrack** | Auditoria de autenticação de alta velocidade em rede. |
| **John the Ripper** | Quebra *offline* de hashes de senhas. |
| **WPScan** | Análise e enumeração específica para sites WordPress. |
| **Patator** | Framework em Python altamente customizável para testes de força bruta. |

---

## 3. Entendendo o Medusa

O **Medusa** é uma ferramenta de código aberto voltada para avaliar a resistência de mecanismos de autenticação em ambientes autorizados e controlados.

### Estrutura Conceitual de Comando

```bash
medusa -h <IP_DO_ALVO> -U usuarios.txt -P senhas.txt -M <MODULO> -t 4
```

| Parâmetro | Função |
| :--- | :--- |
| `-h` | Define o endereço do host alvo. |
| `-u` / `-U` | Informa um único usuário (`-u`) ou um arquivo de lista de usuários (`-U`). |
| `-p` / `-P` | Informa uma única senha (`-p`) ou uma wordlist de senhas (`-P`). |
| `-M` | Seleciona o módulo do serviço (ex.: `ftp`, `smbnt`, `web-form`, `ssh`). |
| `-t` | Define o número de conexões/threads paralelas. |

### Limitações Observadas

Em cenários web modernos, o Medusa pode encontrar limitações nativas para lidar com tokens dinâmicos (**anti-CSRF**), captchas, cabeçalhos customizados e proteções de **WAF**, situações em que ferramentas complementares ou scripts específicos costumam ser necessários.

---

## 4. Wordlists e o Risco de Senhas Fracas

**Wordlists** são arquivos de texto contendo listas de usuários ou possíveis senhas usados em auditorias para verificar se há credenciais previsíveis em uso.

Exemplos clássicos de senhas que não devem ser utilizadas:

* `123456` / `12345678`
* `password` / `admin123`
* `qwerty` / `root` / `msfadmin`

---

## 5. Cenários de Estudo

### 5.1 FTP (File Transfer Protocol)

* **Risco:** uso de credenciais fracas/padrão e tráfego de autenticação em texto claro.
* **Mitigação:** migrar para **SFTP** ou **FTPS**, remover contas padrão/desnecessárias e aplicar políticas de senhas fortes com monitoramento de falhas.

### 5.2 Aplicação Web (DVWA)

* **Risco:** formulários de login sem limitação de tentativas, sem proteção contra automação ou sem validação de sessão robusta.
* **Mitigação:** implementar *rate limiting*, CAPTCHA após falhas repetidas, tokens anti-CSRF, **MFA** e registro detalhado de eventos de autenticação.

### 5.3 SMB (Server Message Block)

* **Risco:** exposição de compartilhamentos em rede, enumeração de usuários e *password spraying* contra contas de domínio ou locais.
* **Mitigação:** desativar **SMBv1**, restringir portas `139/445` à rede interna/VPN, bloquear listagem anônima, aplicar princípio do menor privilégio e monitorar eventos de logon.

---

## 6. Estratégias de Prevenção e Detecção

**Medidas Preventivas**

1. Exigir senhas longas, complexas e exclusivas (com uso de gerenciadores de senhas).
2. Ativar **Autenticação Multifator (MFA)** em todos os serviços críticos.
3. Aplicar *rate limiting* e bloqueio temporário/progressivo de contas (calibrado para evitar negação de serviço).
4. Desabilitar serviços, protocolos legados e contas inativas.
5. Manter sistemas operacionais, servidores e aplicações sempre atualizados.

**Indicadores de Tentativa de Ataque (Monitoramento)**

* Picos de falhas de autenticação em curtos intervalos de tempo.
* Múltiplas tentativas distribuídas entre várias contas (*password spraying*).
* Logins originados de IPs incomuns ou em horários atípicos.
* Correlação desses eventos em soluções de SIEM/EDR (ex.: análise de `auth.log` no Linux ou eventos de segurança no Windows).

---

## Aprendizados Adquiridos

Com este estudo, foi possível consolidar os fundamentos de segurança em autenticação, compreendendo tanto a perspectiva ofensiva (como vetores de força bruta e *password spraying* exploram falhas simples) quanto a defensiva (como *hardening*, políticas de acesso e monitoramento reduzem drasticamente o risco de comprometimento).

---


**Autor:** Daniel Martins Freire Lima\
Estudante de Segurança da Informação | Analista de Infraestrutura e Segurança
