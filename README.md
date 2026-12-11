# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

> **Aviso Legal:** Todos os testes e procedimentos descritos neste repositório foram realizados exclusivamente em ambiente de laboratório controlado e autorizado, com fins estritamente educacionais.

## 1. Objetivo do Projeto
Este repositório documenta uma auditoria prática de segurança focada na avaliação da robustez de autenticação do protocolo **FTP (File Transfer Protocol)**. O objetivo é compreender o funcionamento de ataques de força bruta (*brute force*), utilizar o **Medusa** no **Kali Linux** para identificar credenciais fracas em ambiente controlado e propor medidas eficazes de mitigação.

---

## 2. Ambiente de Laboratório
Para a execução dos testes, foi montada a seguinte topologia em rede isolada:

* **Máquina Atacante:** Kali Linux (`192.168.56.10`)
* **Máquina Alvo:** Metasploitable 2 / Servidor Linux de Teste (`192.168.56.11`)
* **Serviço Avaliado:** FTP (Porta `21/TCP`)
* **Ferramentas Utilizadas:**
  * `Nmap` (reconhecimento e enumeração de serviços)
  * `Medusa` (auditoria de autenticação / força bruta)
  * Wordlists personalizadas (localizadas na pasta `/home/kali/Projects`)

---

## 3. Estrutura do Repositório

```text
brute-force-medusa-kali-linux/
├── README.md
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
└── images/
    ├── 01-nmap-ftp.png
    ├── 02-wordlists.png
    ├── 03-medusa-ataque.png
    └── 04-acesso-ftp.png
