*This project was created as part of the 42 curriculum by rosousa-.*

---

# Born2beroot

[🇧🇷 Versão em Português](#portugues) | [🇺🇸 English Version](#english)

## <a id="portugues"></a>🇧🇷 Versão em Português

Aqui começa o seu texto em português.

---

*Este projeto foi criado como parte do currículo da 42 por rosousa-.*

---

## 📝 Descrição

O **Born2beroot** é um projeto de introdução à administração de sistemas e infraestrutura. O objetivo principal é configurar o seu próprio servidor em uma Máquina Virtual (VM) rodando um sistema operacional Linux (Debian ou CentOS, sendo o Debian a escolha principal). 

Diferente dos projetos de programação em C, este projeto foca na configuração segura e eficiente de um sistema, abordando conceitos essenciais de TI e DevOps:
- **Virtualização:** Uso de hipervisores (VirtualBox) para criar máquinas virtuais.
- **Particionamento LVM:** Criação de discos lógicos criptografados para gerenciamento dinâmico de armazenamento.
- **Segurança e Redes:** Configuração de firewall (UFW) e do serviço SSH para conexões remotas seguras na porta 4242.
- **Gerenciamento de Usuários:** Criação de grupos, políticas rigorosas de senhas e configuração detalhada do arquivo `sudoers`.
- **Bash Scripting e Cron:** Desenvolvimento de um script de monitoramento de sistema (`monitoring.sh`) que roda periodicamente através do `cron` para exibir dados do servidor (uso de CPU, memória, arquitetura, etc.).

---

## 🛠️ Instruções

### Pré-requisitos
Para testar e rodar o projeto, você precisará do **VirtualBox** instalado no seu computador. Como o projeto final é a própria máquina virtual configurada, não há compilação de código-fonte em C.

### Importação e Execução
Você deve ter acesso ao arquivo da máquina virtual (geralmente com extensão `.vdi` ou uma exportação `.ova`).

1. Abra o VirtualBox.
2. Crie uma nova máquina virtual e anexe o disco virtual do projeto ou importe o arquivo `.ova`.
3. Inicie a máquina.

### Acesso via SSH
A máquina foi configurada para não aceitar conexões diretas via root por questões de segurança. Para acessar o terminal da máquina pelo seu host (após configurar o port forwarding no VirtualBox), use:

```bash
ssh <seu_usuario>@localhost -p 4242
```

---

## 📚 Recursos e Referências
Este projeto exige muita pesquisa na documentação do Linux, comandos de terminal e administração de redes. Abaixo estão os tópicos e referências utilizados:

### Teoria e Lógica
- **LVM (Logical Volume Manager):** Entendimento de volumes físicos, grupos de volumes e volumes lógicos criptografados.
- **Serviço SSH e Firewall:** Compreensão de portas de rede, bloqueio de tráfego com UFW e chaves públicas/privadas (opcional, dependendo do bônus).
- **Bash e Extração de Dados:** Uso intensivo de comandos como `awk`, `grep`, `sed`, `df`, `free`, e `top` para coletar métricas do sistema.

### Referências Externas
- **Debian Administrator's Handbook:** Referência primária para configurações do sistema.
- **Man pages:** Documentação para serviços como `ufw`, `sshd_config`, `sudoers`, e `crontab`.
- **Guias da Comunidade:** Tutoriais sobre a implementação da política de senhas usando o módulo `pam_pwquality`.

## 🤖 Uso de Inteligência Artificial

### 0. IA's
Ferramentas de IA (como Gemini) foram utilizadas como mentores para entender os conceitos de arquitetura Linux, comandos complexos e sintaxe de shell script.

### 1. Explicação de Conceitos:
- Clarificou a diferença fundamental entre particionamento padrão e LVM, ajudando a visualizar a "camada de abstração" que o LVM cria.
- Explicação do funcionamento do `cron` e da sintaxe de agendamento (`*/10 * * * *`).

### 2. Criação do Script (monitoring.sh):
- Auxílio na construção de expressões regulares e sintaxes eficientes de `awk` para extrair os dados limpos do sistema (ex: pegar apenas a porcentagem de uso do disco).
- Dicas de formatação da saída com `wall` para exibir a mensagem em todos os terminais ativos.

### 3. README.md
- A IA auxiliou na criação e formatação deste arquivo README.md, estruturando os comandos e conceitos aprendidos.

---

## <a id="english"></a>English Version 🇺🇸
[🇧🇷 Versão em Português](#portugues)

Here starts your text in English.

---
*This project was created as part of the 42 curriculum by rosousa-.*

---
## 📝 Description

**Born2beroot** is an introductory project to system administration and infrastructure. The main goal is to set up your own server in a Virtual Machine (VM) running a Linux operating system (Debian or CentOS, with Debian being the primary choice).

Unlike C programming projects, this project focuses on the secure and efficient configuration of a system, covering essential IT and DevOps concepts:
- **Virtualization:** Use of hypervisors (VirtualBox) to create virtual machines.
- **LVM Partitioning:** Creation of encrypted logical disks for dynamic storage management.
- **Security and Networking:** Configuration of a firewall (UFW) and SSH service for secure remote connections on port 4242.
- **User Management:** Creation of groups, strict password policies, and detailed configuration of the `sudoers` file.
- **Bash Scripting and Cron:** Development of a system monitoring script (`monitoring.sh`) that runs periodically via `cron` to display server data (CPU usage, memory, architecture, etc.).

---

## 🛠️ Instructions

### Prerequisites
To test and run the project, you will need **VirtualBox** installed on your computer. Since the final project is the configured virtual machine itself, there is no C source code compilation.

### Importing and Execution
You must have access to the virtual machine file (usually with a `.vdi` extension or an `.ova` export).

1. Open VirtualBox.
2. Create a new virtual machine and attach the project's virtual disk or import the `.ova` file.
3. Start the machine.

### SSH Access
The machine has been configured to refuse direct root connections for security reasons. To access the machine's terminal from your host (after configuring port forwarding in VirtualBox), use:

```bash
ssh <your_username>@localhost -p 4242
```

---

## 📚 Resources and References

This project requires extensive research into Linux documentation, terminal commands, and network administration. Below are the topics and references used:

### Theory and Logic
- **LVM (Logical Volume Manager):** Understanding physical volumes, volume groups, and encrypted logical volumes.
- **SSH Service and Firewall:** Comprehension of network ports, traffic blocking with UFW, and public/private keys (optional, depending on bonuses).
- **Bash and Data Extraction:** Intensive use of commands like `awk`, `grep`, `sed`, `df`, `free`, and `top` to collect system metrics.

### External References
- **Debian Administrator's Handbook:** Primary reference for system configurations.
- **Man pages:** Documentation for services like `ufw`, `sshd_config`, `sudoers`, and `crontab`.
- **Community Guides:** Tutorials on implementing password policies using the `pam_pwquality` module.

## 🤖 AI Usage

### 0. AIs
AI tools (such as Gemini) were used as mentors to understand Linux architecture concepts, complex commands, and shell script syntax.

### 1. Explanation of Concepts:
- Clarified the fundamental difference between standard partitioning and LVM, helping to visualize the "abstraction layer" that LVM creates.
- Explanation of how `cron` works and its scheduling syntax (`*/10 * * * *`).

### 2. Script Creation (monitoring.sh):
- Assistance in building regular regular expressions and efficient `awk` syntax to extract clean system data (e.g., getting only the disk usage percentage).
- Tips on formatting the output with `wall` to broadcast the message to all active terminals.

### 3. README.md
- The AI assisted in creating and formatting this README.md file, structuring the commands and concepts learned.
