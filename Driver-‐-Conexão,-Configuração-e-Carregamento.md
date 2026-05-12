
# Configuração e Carregamento Inicial do Driver SmartLamp

Este relatório documenta o processo de preparação do ambiente, compilação e inserção do driver customizado `probe_2025` no kernel Linux para o projeto SmartLamp.

## 1. Identificação do Hardware (VendorID e ProductID)
Para que o driver reconheça o hardware específico da Equipe ESP, precisamos identificar os identificadores únicos do dispositivo USB via comando `lsusb`.

*   **Procedimento:** Com o SmartLamp conectado, execute `lsusb` no terminal.
*   **Exemplo de saída:** `Bus 001 Device 005: ID 10c4:ea60 Silicon Labs CP210x UART Bridge`
*   **Extração de dados:** 
    *   O **VendorID** é o primeiro bloco (`10c4`).
    *   O **ProductID** é o segundo bloco (`ea60`).
*   **Aplicação no Código:** No arquivo `probe_2025.c`, os valores devem ser convertidos para o formato hexadecimal adicionando o prefixo **0x**. Exemplo: `0x10C4` e `0xEA60`.

---

## 2. Configuração do Blacklist
O sistema Linux possui um driver nativo chamado `cp210x` que reconhece automaticamente pontes USB-to-UART. 

*   **Por que usar o Blacklist?** Se o driver padrão for carregado, ele "assume" o controle do dispositivo, impedindo que o nosso driver customizado (`probe_2025`) consiga se anexar (bind) ao SmartLamp.
*   **Configuração:** Editamos o arquivo `/etc/modprobe.d/blacklist.conf` e adicionamos a diretiva:
    ```bash
    blacklist cp210x
    ```
*   **O que aconteceria sem isso?** O kernel associaria o SmartLamp ao driver genérico e as mensagens de log customizadas do nosso projeto não apareceriam, pois o dispositivo estaria "ocupado".

---

## 3. Guia de Referência Rápida (Comandos)

Utilize esta seção como consulta para o ciclo de desenvolvimento do driver:

| Ação | Comando |
| :--- | :--- |
| **Compilar o driver** | `make` |
| **Carregar o módulo** | `sudo insmod probe_2025.ko` |
| **Verificar se está carregado** | `lsmod` |
| **Logs em tempo real** | `sudo dmesg -w` |
| **Descarregar o módulo** | `sudo rmmod probe_2025` |

Nota: Para facilitar a busca do driver no lsmod use um pipe com `grep [nome do driver]` para filtrar a busca

---

## 4. Verificação de Sucesso
Após a carga do módulo com `insmod`, o log do sistema (`dmesg`) deve confirmar que o driver reconheceu o SmartLamp e executou a rotina de `probe`.

**Evidência de Carregamento:**
<img width="825" height="276" alt="Logs dmesg SmartLamp" src="[https://github.com/user-attachments/assets/7b7aa6fe-391e-4ad5-Aqui](https://github.com/user-attachments/assets/7b7aa6fe-391e-4ad5-Aqui) está o conteúdo estruturado e refinado para a sua Wiki no GitHub, seguindo exatamente os requisitos da tarefa e mantendo um tom profissional e técnico.

---

## 5. Dificuldades Encontradas e Soluções
*   **Persistência do Driver Padrão:** Mesmo após adicionar o `cp210x` à blacklist, notamos que ele permanecia carregado se o dispositivo já estivesse plugado.
    *   **Solução:** Foi necessário descarregar o driver manualmente uma única vez com `sudo rmmod cp210x` antes de prosseguir. Aprendemos, com auxílio do Professor Mateus, que a blacklist impede o carregamento *automático*, mas não remove módulos que já residem na memória do kernel.
*   **Formatação Hexadecimal:** No início, houve dúvida se o ID deveria ser inserido como string ou número.
    *   **Solução:** Confirmamos que para o cabeçalho do driver, o formato deve ser numérico hexadecimal (`0xXXXX`).

---

## 6. Contribuintes
*   **João Victor Heringer:** Implementação do código-fonte `probe_2025.c`, configuração do Makefile e testes de carga/descarga do módulo.