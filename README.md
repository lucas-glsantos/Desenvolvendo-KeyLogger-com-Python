# ⌨ Desenvolvendo KeyLogger com Python

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

## 📝 Descrição do Projeto
Este projeto consiste num script em Python desenvolvido para monitorizar e registar as teclas premidas num sistema. Foi criado com o objetivo de estudar a interação entre software e hardware através de bibliotecas de manipulação de periféricos (`pynput`) e a persistência de dados em ficheiros de log com carimbos de data/hora (timestamps).

**⚠️ AVISO LEGAL:** Este projeto foi desenvolvido estritamente para fins educativos e de aprendizagem sobre cibersegurança. O uso deste software em computadores sem a autorização explícita do proprietário é ilegal e antiético.

---

## ⚙️ Stack Tecnológica

* **Linguagem:** Python 3.x
* **pynput**
---

## 🧠 Conhecimentos Adquiridos

### 1. Programação Assíncrona e Listeners
Aprendi a implementar um *Event Listener* (ouvinte de eventos) que corre em segundo plano sem bloquear a execução principal do programa, utilizando o conceito de Threads da biblioteca `pynput`.

### 2. Manipulação de Ficheiros e Codificação
* Utilização de **Context Managers** (`with open...`) para garantir a integridade do ficheiro de log.
* Implementação de codificação **UTF-8** para suportar caracteres especiais e acentuação.
* Gestão de modos de abertura de ficheiro (`a` de *append*) para evitar a sobreposição de dados.

### 3. Tratamento de Erros e Exceções
Desenvolvimento de uma lógica robusta para lidar com teclas que não possuem representação de caractere (como `Shift`, `Enter` ou `F1`), utilizando blocos `try/except` e verificações de atributos (`hasattr`).

### 4. Formatação de Dados (Timestamps)
Domínio da biblioteca `datetime` para formatar strings de tempo, permitindo uma análise precisa de quando cada evento ocorreu.

---

## 🛡️ Práticas de Segurança e Prevenção

O desenvolvimento deste projeto permitiu compreender como malwares deste tipo operam, o que é fundamental para a defesa de sistemas. Aqui estão as principais práticas para prevenir a execução de scripts maliciosos:

* **Princípio do Menor Privilégio:** Nunca execute scripts ou aplicações de fontes desconhecidas com privilégios de Administrador. A maioria dos keyloggers precisa de permissões elevadas para capturar teclas em janelas de sistema.
* **Monitorização de Processos:** Verifique regularmente o "Gestor de Tarefas" (ou `htop` em Linux) por processos suspeitos que consumam recursos em segundo plano.
* **Uso de Antivírus e EDR:** Soluções modernas de segurança detetam comportamentos típicos de *hooking* de teclado (como os usados pelo `pynput`) e bloqueiam o ficheiro executável.
* **Autenticação de Dois Fatores (2FA):** O 2FA é a defesa mais eficaz contra keyloggers. Mesmo que a palavra-passe seja capturada, o atacante não conseguirá aceder à conta sem o segundo fator (token, SMS, app).
* **Teclados Virtuais:** Em transações bancárias ou sensíveis, o uso de teclados virtuais pode mitigar a captura de teclas físicas.

---

## 🛠️ Como Executar (Para testes locais)

1. Instale a dependência:
   ```bash
   pip install pynput
   ```

2. Execute o Script:
    ```
    python nome_do_arquivo.py
    ```

3. O log será gerado no ficheiro keyfile.txt no mesmo diretório.

## Desenvolvedor
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucasglsantos/)
        
Data: Março de 2026