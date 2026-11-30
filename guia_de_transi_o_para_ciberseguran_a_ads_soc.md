# Guia de Transição para Cibersegurança (ADS para Blue Team / SOC)

Este guia foi estruturado para otimizar a conquista do seu **primeiro emprego em Cibersegurança** aproveitando a sua formação em Análise e Desenvolvimento de Sistemas (ADS). O foco principal é a porta de entrada com maior volume de vagas no mercado: **Analista de SOC Nível 1 (Blue Team)**.

---

## Trilha de Estudos (6 Meses)

### Fase 1: Fundamentos de Redes e Sistemas (Meses 1 e 2)
O objetivo aqui é dominar como sistemas e redes funcionam antes de aprender a protegê-los.

- [ ] **Redes de Computadores:** Modelo OSI, TCP/IP, sub-redes, DNS, HTTP/HTTPS, DHCP, SSH, VPN, Firewalls e análise de pacotes.
- [ ] **Linux:** Linha de comando, permissões (`chmod`, `chown`), processos, gerenciamento de serviços, leitura de logs (`/var/log`) e Bash básico.
- [ ] **Windows:** Active Directory (AD), PowerShell básico, Event Viewer (Logs de Segurança) e Registro do Windows.

**Links recomendados para a Fase 1:**
* **TryHackMe (Trilha Pre Security):** [https://tryhackme.com/](https://tryhackme.com/) *(Plataforma guiada excelente para iniciantes)*
* **OverTheWire - Bandit:** [https://overthewire.org/wargames/bandit/](https://overthewire.org/wargames/bandit/) *(Jogo gratuito em terminal para dominar Linux)*
* **Wireshark:** [https://www.wireshark.org/](https://www.wireshark.org/) *(Ferramenta padrão para análise de tráfego de rede)*
* **Cisco Networking Academy (Cursos Gratuitos):** [https://www.netacad.com/](https://www.netacad.com/) *(Ótimo para fundamentos de redes e cibersegurança)*

---

### Fase 2: Segurança Defensiva e Rotina de SOC (Meses 3 e 4)
Aqui você aprende a investigar alertas reais, analisar incidentes e usar as ferramentas do dia a dia de um analista.

- [ ] **Conceitos Core:** Tríade CID (Confidencialidade, Integridade, Disponibilidade), criptografia básica, gestão de vulnerabilidades (CVE/CVSS).
- [ ] **Frameworks de Ameaças:** MITRE ATT&CK e Cyber Kill Chain.
- [ ] **SIEM e Logs:** Coleta e correlação de logs (Splunk, Wazuh ou Elastic/ELK).
- [ ] **Análise de Phishing e Malware:** Leitura de cabeçalhos de e-mail, análise de links e arquivos suspeitos em sandboxes.

**Links recomendados para a Fase 2:**
* **LetsDefend:** [https://letsdefend.io/](https://letsdefend.io/) *(Simulador de SOC com alertas reais para investigação)*
* **TryHackMe (Trilha SOC Level 1):** [https://tryhackme.com/](https://tryhackme.com/)
* **MITRE ATT&CK:** [https://attack.mitre.org/](https://attack.mitre.org/) *(Base de conhecimento global de táticas e técnicas de ataque)*
* **VirusTotal:** [https://www.virustotal.com/](https://www.virustotal.com/) *(Análise de arquivos, hashes, domínios e IPs suspeitos)*
* **ANY.RUN:** [https://any.run/](https://any.run/) *(Sandbox interativa para observar o comportamento de malwares)*

---

### Fase 3: Aproveitando seu Background de ADS (Mês 5)
Seu grande diferencial frente a outros iniciantes: entender código, bancos de dados e aplicações web.

- [ ] **Segurança Web (AppSec):** Estudar o OWASP Top 10 (SQL Injection, XSS, Broken Access Control, IDOR).
- [ ] **Automação com Python:** Criar scripts simples para automatizar tarefas de SOC (ex: consultar IPs suspeitos em APIs ou filtrar grandes arquivos de log).

**Links recomendados para a Fase 3:**
* **PortSwigger Web Security Academy:** [https://portswigger.net/web-security](https://portswigger.net/web-security) *(Melhor plataforma gratuita do mundo para segurança web)*
* **OWASP Top 10:** [https://owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/) *(Lista das vulnerabilidades web mais críticas)*
* **AbuseIPDB (API para projetos em Python):** [https://www.abuseipdb.com/](https://www.abuseipdb.com/) *(Ótimo para criar seu primeiro script de enriquecimento de alertas)*

---

### Fase 4: Home Lab, Portfólio e Certificação (Mês 6)
Transforme o que você estudou em provas concretas para o recrutador.

- [ ] **Home Lab de SIEM:** Instalar o **Wazuh** em uma máquina virtual monitorando uma VM Windows e uma VM Linux. Simular ataques simples (ex: força bruta SSH) e documentar o alerta gerado.
- [ ] **Portfólio Técnico:** Publicar 2 a 3 *write-ups* (relatórios passo a passo) no GitHub ou Medium mostrando seus laboratórios e scripts.
- [ ] **Certificação de Entrada:** Escolher e realizar uma certificação reconhecida pelo mercado.

**Links recomendados para a Fase 4:**
* **Wazuh (SIEM Open Source):** [https://wazuh.com/](https://wazuh.com/) *(Gratuito e muito usado em laboratórios e empresas)*
* **ISC2 Certified in Cybersecurity (CC):** [https://www.isc2.org/certifications/cc](https://www.isc2.org/certifications/cc) *(Certificação de entrada com programas frequentes de treinamento gratuito)*
* **CompTIA Security+:** [https://www.comptia.org/certifications/security](https://www.comptia.org/certifications/security) *(Padrão ouro mais pedido em vagas júnior)*
* **Professor Messer (Aulas gratuitas para Security+ em inglês):** [https://www.professormesser.com/](https://www.professormesser.com/)

---

## Rotina Semanal Sugerida (10h a 12h por semana)

| Dia | Duração | Foco | Atividade Prática |
| :--- | :--- | :--- | :--- |
| **Segunda** | 1h – 1h30 | Teoria + Anotações | Estudo de conceito novo (Redes, Linux ou SOC) e resumo no Notion/Obsidian. |
| **Terça** | 1h – 1h30 | Laboratório Prático | Resolver salas no TryHackMe ou exercícios no LetsDefend sobre o tema de segunda. |
| **Quarta** | 1h – 1h30 | Teoria + Ferramenta | Estudo de ferramenta (Wireshark, Splunk, Event Viewer) ou OWASP Top 10. |
| **Quinta** | 1h – 1h30 | Laboratório Prático | Prática guiada da ferramenta estudada na quarta-feira. |
| **Sexta** | 1h | Revisão e Carreira | Revisar anotações da semana, ajustar LinkedIn e mapear requisitos de vagas Júnior/Trainee. |
| **Sábado** | 3h | Projeto / Home Lab | Montar VMs, testar detecções no SIEM, escrever scripts em Python ou redigir um *write-up*. |
| **Domingo** | Livre (ou 1h) | Descanso / Leitura | Descanso obrigatório. Opcional: ler notícias de incidentes reais para ganhar vocabulário. |

---

## Recursos Extras e Empregabilidade

### Acompanhamento de Mercado e Mapas de Estudo
* **Roadmap de Cibersegurança:** [https://roadmap.sh/cyber-security](https://roadmap.sh/cyber-security) *(Visão geral visual de toda a área)*
* **The Hacker News:** [https://thehackernews.com/](https://thehackernews.com/) *(Principal portal de notícias sobre incidentes e vulnerabilidades)*

### Checklist de Empregabilidade (A partir do Mês 4)
- [ ] **Palavras-chave no Currículo e LinkedIn:** `TCP/IP`, `Linux`, `Active Directory`, `SIEM`, `Wazuh`, `Wireshark`, `Análise de Logs`, `OWASP Top 10`, `MITRE ATT&CK`, `Python`, `SOC`.
- [ ] **Vagas-alvo:** Analista de SOC Nível 1 (N1), Analista de Segurança da Informação Júnior, Trainee em Cibersegurança, Analista de Suporte N2 / Infraestrutura (em empresas com área interna de segurança).
- [ ] **GitHub atualizado:** Pelo menos 1 repositório com scripts de automação em Python voltados para segurança e documentação do seu Home Lab.