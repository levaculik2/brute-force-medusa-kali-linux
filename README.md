# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

> **Aviso Legal:** Todos os testes e procedimentos descritos neste repositório foram realizados exclusivamente em ambiente de laboratório controlado e autorizado, com fins estritamente educacionais.

## 1. Objetivo do Projeto

Este repositório documenta uma auditoria prática de segurança focada na avaliação da robustez de autenticação do protocolo **FTP (File Transfer Protocol)**. O objetivo é compreender o funcionamento de ataques de força bruta (*brute force*), utilizar o **Medusa** no **Kali Linux** para identificar credenciais fracas em ambiente controlado e propor medidas eficazes de mitigação.

---

## 2. Ambiente de Laboratório

Para a execução dos testes, foi montada a seguinte topologia em rede isolada:

- **Máquina Atacante:** Kali Linux (`192.168.56.10`)
- **Máquina Alvo:** Metasploitable 2 / Servidor Linux de Teste (`192.168.56.11`)
- **Serviço Avaliado:** FTP (Porta `21/TCP`)
- **Ferramentas Utilizadas:**
  - `Nmap` (reconhecimento e enumeração de serviços)
  - `Medusa` (auditoria de autenticação / força bruta)
  - Wordlists personalizadas (localizadas na pasta `/home/kali/Projects`)

---

## 3. Estrutura do Repositório

```
brute-force-medusa-kali-linux/
├── README.md
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
└── images/
    ├── 1-nmap_projeto_DIO.png
    ├── 2-wordlists_projeto_DIO.png
    ├── 3-medusa_ataque_DIO.png
    └── 4-acesso_ftp_DIO.png
```

---

## 4. Passo a Passo da Execução

### 4.1. Reconhecimento e Enumeração

Antes de iniciar qualquer teste de autenticação, foi realizada uma varredura com o **Nmap** para confirmar se a porta `21` estava aberta e identificar a versão do servidor FTP em execução:

```bash
nmap -sV -p 21 192.168.56.11
```

**Resultado observado:**
- Porta `21/tcp` identificada como `open` (ex.: `vsftpd 2.3.4`).
- O serviço aceita conexões remotas sem bloqueio imediato por tentativas falhadas.

![Varredura Nmap na porta FTP](images/1-nmap_projeto_DIO.png)

---

### 4.2. Preparação das Wordlists

Para tornar o teste mais eficiente e realista em ambiente de laboratório, foram preparadas duas listas de texto simples na pasta `/wordlists`:

- `users.txt`: contendo possíveis nomes de utilizadores.
- `passwords.txt`: contendo senhas comuns e padrões fracos.

![Wordlists de usuários e senhas](images/2-wordlists_projeto_DIO.png)

---

### 4.3. Execução do Teste com Medusa

Com o alvo mapeado e as listas definidas, foi executado o **Medusa** utilizando o módulo `ftp` para testar as combinações de utilizador e senha:

```bash
medusa -h 192.168.56.11 -U users.txt -P passwords.txt -M ftp -t 6
```

**Parâmetros utilizados:**
- `-h`: endereço IP do servidor alvo (`192.168.56.11`).
- `-U`: caminho para o arquivo com a lista de utilizadores.
- `-P`: caminho para o arquivo com a lista de senhas.
- `-M ftp`: especifica o módulo do protocolo FTP.
- `-t 6`: define o número de *threads* simultâneas para controlar a velocidade das requisições.

**Resultado obtido:**

O Medusa identificou com sucesso uma combinação válida de credenciais no serviço avaliado (destacada como `[SUCCESS]` no terminal).

![Resultado do ataque com Medusa](images/3-medusa_ataque_DIO.png)

---

### 4.4. Validação do Acesso

Para confirmar a vulnerabilidade, foi realizada uma conexão manual ao servidor FTP utilizando as credenciais descobertas:

```bash
ftp 192.168.56.11
```

![Acesso validado ao servidor FTP](images/4-acesso_ftp_DIO.png)

---

## 5. Vulnerabilidades Identificadas e Mitigações

Durante a análise, ficaram evidentes três falhas principais no ambiente testado:

1. **Uso de credenciais fracas ou padrão**
   Senhas simples e previsíveis facilitam a descoberta automatizada por dicionário ou força bruta.
   - **Mitigação:** Aplicar políticas de senhas fortes (comprimento mínimo, complexidade e proibição de credenciais padrão).

2. **Ausência de bloqueio por tentativas falhadas (*Brute Force Protection*)**
   O servidor permitiu múltiplas tentativas consecutivas sem atraso ou bloqueio.
   - **Mitigação:** Implementar ferramentas como **Fail2Ban** para bloquear temporariamente IPs após um limite de falhas de login e configurar *rate limiting*.

3. **Protocolo inseguro (tráfego em texto claro)**
   O FTP tradicional transmite usuário, senha e dados sem criptografia.
   - **Mitigação:** Substituir o FTP tradicional por **SFTP (SSH File Transfer Protocol)** ou **FTPS**, garantindo confidencialidade no transporte das credenciais.

---

## 6. Conclusão e Aprendizados

A prática demonstrou como serviços mal configurados e credenciais fracas expõem sistemas a acessos não autorizados. Além do domínio técnico das ferramentas `Nmap` e `Medusa` no Kali Linux, o exercício reforçou a importância de documentar evidências de forma estruturada e traduzir falhas técnicas em recomendações práticas de defesa.
