# 🛡️ Simulação Educacional de Ransomware e Keylogger em Python + Estratégias de Defesa

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.15.3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Ambiente](https://img.shields.io/badge/VM-Windows%2011%20%7C%20VirtualBox-0078D6?style=for-the-badge&logo=windows11&logoColor=white)
![Cibersegurança](https://img.shields.io/badge/Foco-Ciberseguran%C3%A7a%20%26%20Defesa-red?style=for-the-badge)
![DIO](https://img.shields.io/badge/Desafio-DIO-1E1E1E?style=for-the-badge)

> [!CAUTION]
> **Aviso Legal e Ético (Disclaimer):** Este repositório tem caráter **estritamente educacional e defensivo**, desenvolvido como parte de um desafio prático de cibersegurança. Todo o experimento foi conduzido em uma **máquina virtual Windows 11 descartável e isolada** no Oracle VirtualBox, contendo apenas arquivos fictícios criados para teste e utilizando um serviço de e-mail sandbox descartável (**Ethereal Email**). O uso de técnicas ofensivas contra sistemas de terceiros ou sem autorização expressa é ilegal e antiético. O objetivo deste projeto é compreender o funcionamento dessas ameaças para **prevenir, detectar e mitigar incidentes reais**.

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Cenário Simulado e Fluxo do Experimento](#-cenário-simulado-e-fluxo-do-experimento)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Ambiente de Laboratório](#-ambiente-de-laboratório)
- [Etapa 1: Preparação da VM Windows 11](#-etapa-1-preparação-da-vm-windows-11)
- [Etapa 2: Ransomware Simulado (Criptografia e Descriptografia)](#-etapa-2-ransomware-simulado-criptografia-e-descriptografia)
- [Etapa 3: Keylogger Simulado (Execução Silenciosa e Envio de Logs)](#-etapa-3-keylogger-simulado-execução-silenciosa-e-envio-de-logs)
- [Estratégias de Defesa, Detecção e Mitigação](#-estratégias-de-defesa-detecção-e-mitigação)
- [Reflexão Pessoal e Aprendizados](#-reflexão-pessoal-e-aprendizados)
- [Tecnologias e Recursos Utilizados](#-tecnologias-e-recursos-utilizados)
- [Referências](#-referências)
- [Autor](#-autor)

---

## 📖 Sobre o Projeto

Este projeto documenta o desafio prático **"Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger"**, proposto na **DIO (Digital Innovation One)**.

Para a realização prática, criei uma **máquina virtual com Windows 11** no Oracle VirtualBox, simulando um cenário em que um agente malicioso obtém **tempo e acesso à máquina** (com antivírus e firewall desabilitados na VM isolada). Dentro desse ambiente controlado, instalei o **Python**, o **VS Code** e as bibliotecas **`cryptography`** e **`pynput`**, desenvolvi scripts de **criptografia/descriptografia** (baseados em pesquisas online e no material de aula) e implementei um **keylogger** (com base no script visto em aula) configurado para **rodar sem notificar o usuário**, registrando todo o processo em código e capturas de tela disponíveis neste repositório.

---

## 🎭 Cenário Simulado e Fluxo do Experimento

O experimento modela uma estação Windows 11 comprometida em ambiente controlado (acesso à máquina com privilégios elevados e proteções locais desativadas), permitindo observar na prática tanto o funcionamento dos scripts quanto as barreiras que impediriam o ataque no mundo real:

```mermaid
flowchart LR
    A["1. VM Windows 11 (VirtualBox)"] --> B["2. Antivírus e Firewall Desativados (VM)"]
    B --> C["3. Instalação do Python, VS Code, cryptography e pynput"]
    C --> D["4. Ransomware Simulado (Criptografia e Descriptografia)"]
    C --> E["5. Keylogger Simulado (Execução Silenciosa + Log + Ethereal Email)"]
    D --> F["6. Análise Defensiva e Reflexões"]
    E --> F
```

---

## 📁 Estrutura do Repositório

```text
.
├── imagens/                    # Capturas de tela registradas durante todas as etapas na VM Windows 11
│   ├── Screenshot 2026-12-18 192856.png   # Verificação do Python 3.15.3 na VM
│   ├── Screenshot 2026-12-18 201245.png   # dados_confidenciais.txt antes da criptografia
│   ├── Screenshot 2026-12-18 201253.png   # senhas.txt antes da criptografia
│   ├── Screenshot 2026-12-18 201944.png   # Instalação da biblioteca cryptography via pip
│   ├── Screenshot 2026-12-19 084840.png   # Execução da criptografia dos arquivos .txt
│   ├── Screenshot 2026-12-19 084855.png   # dados_confidenciais.txt criptografado
│   ├── Screenshot 2026-12-19 084907.png   # senhas.txt criptografado
│   ├── Screenshot 2026-12-19 084927.png   # Execução da descriptografia e recuperação dos dados
│   ├── Screenshot 2026-12-19 084941.png   # dados_confidenciais.txt restaurado
│   ├── Screenshot 2026-12-19 084950.png   # senhas.txt restaurado
│   ├── Screenshot 2026-12-19 091811.png   # Inicialização silenciosa do keylogger (.pyw)
│   ├── Screenshot 2026-12-19 091823.png   # Diretório do keylogger e execução do envio por e-mail
│   ├── Screenshot 2026-12-19 091838.png   # Texto fictício digitado durante o teste
│   ├── Screenshot 2026-12-19 091846.png   # Teclas registradas no arquivo log.txt
│   └── Screenshot 2026-12-19 092418.png   # Recebimento do log na caixa de testes Ethereal Email
├── keylogger.zip               # Pacote compactado do laboratório de keylogger (evita execução acidental)
│   └── keylogger/
│       ├── keylogger.pyw       # Captura silenciosa de teclas em segundo plano
│       ├── keylogger_email.py  # Captura com envio periódico para caixa sandbox (Ethereal Email)
│       └── log.txt             # Exemplo de log fictício gerado durante os testes
├── ransomware.zip              # Pacote compactado do laboratório de ransomware (evita execução acidental)
│   ├── 1.py                    # Script de criptografia dos .txt e geração da nota LEIA ISSO.txt
│   ├── 2.py                    # Script de descriptografia utilizando a chave gerada (keyfile)
│   ├── dados_confidenciais.txt # Arquivo fictício de teste (restaurado)
│   ├── senhas.txt              # Arquivo fictício de teste (exemplo criptografado)
│   └── keyfile                 # Chave Fernet fictícia gerada no ambiente de testes
└── README.md                   # Documentação principal do projeto
```

> [!WARNING]
> **Arquivos compactados por segurança:** Os scripts foram mantidos dentro de `ransomware.zip` e `keylogger.zip` para evitar execução acidental e acionamento indevido de antivírus ao clonar o repositório. **Não extraia nem execute** esses arquivos fora de uma máquina virtual isolada.

---

## 🧪 Ambiente de Laboratório

| Item | Configuração Utilizada |
| :--- | :--- |
| **Virtualizador** | Oracle VirtualBox |
| **Sistema Operacional da VM** | Windows 11 *(VM dedicada de laboratório)* |
| **Editor de Código** | Visual Studio Code (VS Code) |
| **Versão do Python** | Python `3.15.3` |
| **Bibliotecas Instaladas** | `cryptography` (`51.0.1`) e `pynput` |
| **Antivírus e Firewall (na VM)** | **Desabilitados** intencionalmente apenas na VM isolada *(com a segurança ativa, os scripts eram bloqueados)* |
| **Arquivos de Teste** | Arquivos fictícios `.txt` (`dados_confidenciais.txt`, `senhas.txt`) |
| **Serviço de E-mail (Teste)** | [Ethereal Email](https://ethereal.email/) *(servidor SMTP fictício/sandbox para testes seguros)* |

---

## ⚙️ Etapa 1: Preparação da VM Windows 11

Para reproduzir o experimento de forma controlada dentro da máquina virtual:

1. Foi criada uma **VM com Windows 11** no Oracle VirtualBox.
2. O **antivírus e o firewall da VM** foram desabilitados exclusivamente no ambiente de testes, pois com as defesas ativas e atualizadas os scripts eram bloqueados antes de funcionar.
3. Foram instalados o **Python 3.15.3**, o **VS Code** e as dependências **`cryptography`** e **`pynput`** via `pip`.

### Evidências da Preparação

| Python 3.15.3 instalado na VM Windows 11 | Instalação da dependência `cryptography` via `pip` |
| :---: | :---: |
| ![Verificação do Python](imagens/Screenshot%202026-12-18%20192856.png) | ![Instalação do cryptography](imagens/Screenshot%202026-12-18%20201944.png) |

---

## 🔐 Etapa 2: Ransomware Simulado (Criptografia e Descriptografia)

Com base em pesquisas online e nos conceitos vistos em aula, foram criados os scripts `1.py` (criptografia e nota de resgate) e `2.py` (descriptografia), presentes em `ransomware.zip`, utilizando a biblioteca `cryptography` (**Fernet** — criptografia simétrica) para:

- Gerar e salvar uma chave simétrica (`keyfile`);
- Localizar arquivos-alvo `.txt` no diretório de testes (`dados_confidenciais.txt` e `senhas.txt`);
- Criptografar o conteúdo dos arquivos e gerar uma nota simulada (`LEIA ISSO.txt`);
- Descriptografar os arquivos com `2.py` utilizando o `keyfile` salvo, restaurando integralmente o conteúdo original.

### Evidências — Antes da Criptografia

| `dados_confidenciais.txt` (Original) | `senhas.txt` (Original) |
| :---: | :---: |
| ![dados_confidenciais antes](imagens/Screenshot%202026-12-18%20201245.png) | ![senhas antes](imagens/Screenshot%202026-12-18%20201253.png) |

### Evidências — Execução e Arquivos Criptografados

![Execução do script de criptografia](imagens/Screenshot%202026-12-19%20084840.png)

| `dados_confidenciais.txt` (Criptografado) | `senhas.txt` (Criptografado) |
| :---: | :---: |
| ![dados_confidenciais criptografado](imagens/Screenshot%202026-12-19%20084855.png) | ![senhas criptografado](imagens/Screenshot%202026-12-19%20084907.png) |

### Evidências — Descriptografia e Recuperação

![Execução do script de descriptografia](imagens/Screenshot%202026-12-19%20084927.png)

| `dados_confidenciais.txt` (Restaurado) | `senhas.txt` (Restaurado) |
| :---: | :---: |
| ![dados_confidenciais restaurado](imagens/Screenshot%202026-12-19%20084941.png) | ![senhas restaurado](imagens/Screenshot%202026-12-19%20084950.png) |

---

## ⌨️ Etapa 3: Keylogger Simulado (Execução Silenciosa e Envio de Logs)

Com base no script apresentado nas aulas, foram criados os arquivos `keylogger.pyw` e `keylogger_email.py`, presentes em `keylogger.zip`, utilizando **`pynput`** (captura de teclado) e **`smtplib`** (envio de e-mail para caixa de testes):

- **Execução sem notificar o usuário:** o script foi preparado com extensão `.pyw` (`keylogger.pyw`) para rodar sem exibir avisos ou alertas visíveis ao usuário enquanto monitora as teclas pressionadas;
- **Registro local:** as teclas fictícias digitadas durante o teste foram gravadas no arquivo `log.txt`;
- **Envio automatizado em ambiente seguro (`keylogger_email.py`):** os registros capturados foram enviados para uma conta descartável de testes no **Ethereal Email**, validando o fluxo de exfiltração sem expor contas pessoais.

### Evidências do Keylogger

| Inicialização do `keylogger.pyw` | Execução do `keylogger_email.py` no diretório de teste |
| :---: | :---: |
| ![Execução keylogger.pyw](imagens/Screenshot%202026-12-19%20091811.png) | ![Execução keylogger_email.py](imagens/Screenshot%202026-12-19%20091823.png) |

| Texto fictício digitado no Bloco de Notas | Captura gravada no arquivo `log.txt` |
| :---: | :---: |
| ![Texto digitado no teste](imagens/Screenshot%202026-12-19%20091838.png) | ![Conteúdo capturado em log.txt](imagens/Screenshot%202026-12-19%20091846.png) |

#### Recebimento Simulado no Ethereal Email (Caixa Sandbox)

![E-mail de teste recebido no Ethereal Email](imagens/Screenshot%202026-12-19%20092418.png)

---

## 🛡️ Estratégias de Defesa, Detecção e Mitigação

A experiência prática mostrou que cada etapa desse ataque depende de brechas específicas — e pode ser bloqueada por **defesa em profundidade (Defense in Depth)**:

| Camada de Defesa | O que bloqueia / mitiga | Medidas Práticas Recomendadas |
| :--- | :--- | :--- |
| **Antivírus e EDR Atualizados** | **Execução do Ransomware e Keylogger** | Manter proteção em tempo real e heurística/comportamental ativas (como comprovado no teste, defesas atualizadas bloqueiam os scripts), além de ativar *Controlled Folder Access*. |
| **Proteção contra Adulteração (*Tamper Protection*)** | **Desativação do antivírus e firewall** | Habilitar *Tamper Protection* no Windows Defender/EDR e gerenciar políticas centralmente (GPO/Intune), impedindo desativação local e disparando alertas no SIEM/SOC. |
| **Firewall (Entrada e Saída)** | **Exfiltração do Keylogger (SMTP)** | Filtrar conexões de saída não autorizadas (ex.: portas `587`, `465`, `25` iniciadas por scripts ou processos desconhecidos) e monitorar tráfego anômalo. |
| **Segurança Física e Bloqueio de Sessão** | **Tempo e acesso físico à estação** | Adotar bloqueio automático de tela por inatividade, hábito de travar a estação (`Win + L`), criptografia de disco (**BitLocker**) e controle de acesso físico. |
| **Menor Privilégio e Controle de Aplicações** | **Instalação de ferramentas (Python/VS Code) e execução de binários** | Remover direitos de administrador de contas comuns, manter UAC rigoroso e aplicar **AppLocker / WDAC** para barrar instaladores, scripts e executáveis não autorizados (incluindo binários compilados em C). |
| **Backups (Regra 3-2-1)** | **Impacto do Ransomware** | Manter **3** cópias dos dados, em **2** mídias diferentes, sendo **1** **offline/imutável**, eliminando a necessidade de resgate. |
| **Conscientização e MFA** | **Engenharia social e roubo de credenciais** | Treinar usuários contra phishing, downloads não confiáveis e máquinas desbloqueadas, combinando com **MFA (Autenticação Multifator)** para mitigar senhas capturadas por keyloggers. |

---

## 💡 Reflexão Pessoal e Aprendizados

Com este estudo prático foi possível tirar conclusões importantes sobre cibersegurança no mundo real:

- **Importância de antivírus e firewall atualizados e ativos:** na prática, **com as proteções de segurança ativas, não era possível utilizar os scripts**. Isso evidencia como manter o antivírus/EDR e o firewall sempre ativos, atualizados e protegidos contra desativação local é uma barreira essencial.
- **Limitações do ambiente controlado e escolha de linguagem:** é importante ressaltar que todo o teste ocorreu em um **ambiente controlado**. Em um cenário real, um atacante enfrentaria grandes dificuldades para percorrer todos esses passos manualmente (desabilitar defesas, instalar Python e bibliotecas e rodar os scripts). Por isso, em ataques reais, seria mais provável e prático utilizar uma linguagem compilada e nativa — como **C** — em vez de Python, eliminando a dependência de interpretadores e pacotes externos na máquina-alvo.
- **O risco real quando há tempo e acesso:** apesar dessas barreiras, o experimento também deixa claro que, **com tempo e acesso** a uma estação vulnerável ou desprotegida, um agente malicioso consegue executar um ataque de forma relativamente simples e causar alto impacto — tanto sequestrando arquivos quanto capturando credenciais silenciosamente sem notificar o usuário.

---

## 🛠️ Tecnologias e Recursos Utilizados

- **Linguagem:** [Python 3 (`3.15.3`)](https://docs.python.org/3/)
- **Criptografia Simétrica:** [Cryptography (Fernet)](https://cryptography.io/)
- **Captura de Eventos de Teclado:** [pynput](https://pypi.org/project/pynput/)
- **Envio de E-mails (SMTP):** [smtplib](https://docs.python.org/3/library/smtplib.html) + [Ethereal Email](https://ethereal.email/)
- **Ambiente de Laboratório:** Oracle VirtualBox (VM Windows 11) e Visual Studio Code

---

## 📚 Referências

- [Documentação Oficial do Python](https://docs.python.org/3/)
- [Documentação do Cryptography (Fernet)](https://cryptography.io/)
- [Documentação da biblioteca pynput](https://pypi.org/project/pynput/)
- [Documentação do módulo smtplib](https://docs.python.org/3/library/smtplib.html)
- [GitHub Docs — Sintaxe básica de escrita e formatação](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [DIO — Digital Innovation One](https://www.dio.me/)

---

## 👤 Autor

Desenvolvido com foco em aprendizado e defesa cibernética por **[SEU NOME]**.

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SEU-USUARIO)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/SEU-LINKEDIN/)
[![DIO](https://img.shields.io/badge/DIO-Profile-blueviolet?style=for-the-badge)](https://www.dio.me/users/SEU-USUARIO-DIO)
