# HYLens: Análise e Simulação de Ameaças Cibernéticas (Ransomware & Keylogger)

## Visão Geral do Projeto

Este repositório é o resultado de um desafio prático e aprofundado em segurança ofensiva e defensiva, focado na **análise e simulação controlada** de duas das ameaças mais prevalentes no cenário cibernético atual: **Ransomware** e **Keylogger**.

O objetivo principal é entender o *modus operandi* dessas ferramentas maliciosas, desde a sua concepção técnica em Python até as estratégias de mitigação e defesa que podemos aplicar no mundo real. **Todo o código aqui presente é estritamente educacional e deve ser executado apenas em ambientes controlados (sandboxes ou máquinas virtuais).**

---

## Estrutura do Repositório

O projeto está organizado em módulos claros, refletindo as duas simulações principais e a documentação de apoio.

| Diretório | Conteúdo | Propósito |
| :--- | :--- | :--- |
| `src/ransomware/` | `simulated_ransom.py` | Script Python para simulação de criptografia e descriptografia de arquivos. |
| `src/keylogger/` | `simulated_keylogger.py` | Script Python para simulação de captura de teclas e envio de logs. |
| `docs/images/` | (Vazio) | Local para armazenar capturas de tela e diagramas do projeto. |
| `.gitignore` | Configuração de exclusão | Garante que arquivos sensíveis (chaves, logs, arquivos criptografados) não sejam versionados. |

## Módulo 1: Ransomware Simulado

O script `simulated_ransom.py` demonstra o ciclo completo de um ataque de Ransomware, utilizando a biblioteca `cryptography` com o algoritmo **Fernet** para simular a criptografia simétrica.

### Como Funciona

1.  **Criação de Arquivos de Teste:** O script cria um diretório `test_files/` com arquivos de extensão `.txt` e `.sim` (simulando documentos e dados).
2.  **Geração da Chave:** Uma chave Fernet é gerada e salva no arquivo `encryption.key`.
3.  **Criptografia:** O script varre o diretório de teste, criptografa os arquivos com as extensões alvo e anexa a extensão `.locked` (ou similar).
4.  **Mensagem de Resgate:** Um arquivo `READ_ME_TO_RECOVER_YOUR_FILES.txt` é criado, simulando a nota de resgate.
5.  **Descriptografia:** Ao ser executado com o comando de descriptografia, o script utiliza a chave salva para reverter o processo e restaurar os arquivos.

### Execução (Ambiente de Teste)

**Pré-requisito:** Instalar a biblioteca `cryptography`.
```bash
pip install cryptography
```

**1. Criar Arquivos de Teste:**
```bash
python3 src/ransomware/simulated_ransom.py create_files
```

**2. Simular Criptografia:**
```bash
python3 src/ransomware/simulated_ransom.py encrypt
```

**3. Simular Descriptografia:**
```bash
python3 src/ransomware/simulated_ransom.py decrypt
```

---

## Módulo 2: Keylogger Simulado

O script `simulated_keylogger.py` utiliza a biblioteca `pynput` para capturar eventos de teclado, simulando a coleta de informações sensíveis.

### Como Funciona

1.  **Captura de Eventos:** O `pynput.keyboard.Listener` monitora as teclas pressionadas.
2.  **Registro:** As teclas são registradas em um arquivo de log (`keylog.txt`). Teclas especiais são formatadas (ex: `[ENTER]`, `[SHIFT]`).
3.  **Furtividade (Simulada):** O script é projetado para rodar em *background* (em um ambiente real, seria ofuscado e persistente).
4.  **Exfiltração de Dados:** Uma *thread* separada simula o envio periódico do conteúdo do `keylog.txt` para um e-mail de atacante (simulado), limpando o arquivo local após o "envio".

### Execução (Ambiente de Teste)

**Pré-requisito:** Instalar a biblioteca `pynput`.
```bash
pip install pynput
```

**1. Iniciar o Keylogger:**
```bash
python3 src/keylogger/simulated_keylogger.py
```
*Pressione algumas teclas e, em seguida, **ESC** para parar o script.*

---

## Reflexão e Estratégias de Defesa

A verdadeira lição deste projeto reside na compreensão de como nos proteger. A simulação mostra que a eficácia de um ataque depende da falta de preparo e da exploração de vulnerabilidades humanas e sistêmicas.

| Ameaça | Estratégias de Defesa (Mitigação) |
| :--- | :--- |
| **Ransomware** | **Backup 3-2-1:** Mantenha 3 cópias dos dados, em 2 tipos de mídia diferentes, com 1 cópia *off-site* (desconectada). **Segmentação de Rede:** Limitar o acesso do malware a outros sistemas. **Antivírus/EDR:** Soluções que detectam e bloqueiam comportamentos de criptografia suspeitos. |
| **Keylogger** | **Autenticação Multifator (MFA):** Mesmo que a senha seja capturada, o segundo fator impede o acesso. **Gerenciadores de Senhas:** Evitam a digitação manual de credenciais. **Monitoramento de Processos:** Identificar processos desconhecidos ou com comportamento suspeito (ex: monitoramento de teclado). |

### Dicas Práticas de Segurança

> "A segurança não é um produto, mas um processo." - **Bruce Schneier**

1.  **Conscientização do Usuário:** A principal porta de entrada para Keyloggers e Ransomware é o *Phishing* ou a execução de anexos maliciosos. Treinamento contínuo é a defesa mais barata e eficaz.
2.  **Princípio do Menor Privilégio (PoLP):** Limitar as permissões de usuários e aplicações. Um Ransomware só pode criptografar o que o usuário que o executa tem permissão para acessar.
3.  **Patch Management:** Manter sistemas operacionais e softwares atualizados para corrigir vulnerabilidades conhecidas.# hylens-RANSOM-defi
