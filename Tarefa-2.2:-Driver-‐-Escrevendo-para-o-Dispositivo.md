# 1. Descreva os parâmetros da função usb_bulk_msg utilizados na escrita e o que cada um representa.

Parametros da funçao usb_bulk_msg
<img width="707" height="46" alt="image" src="https://github.com/user-attachments/assets/0e63c78c-0bf5-438b-85f9-04f801465a23" />

**smartlamp_device:**
Ponteiro para o dispositivo USB (nesse caso, a ESP32 que utilizamos). 

** usb_sndbulkpipe(smartlamp_device, usb_out): **
Cria o canal de comunicação (pipe). "usb_sndbulkpipe" define que a transferência é de saída (direção OUT, do host para o dispositivo). Ela vincula o dispositivo smartlamp_device ao endereço de endpoint contido na variável usb_out.

** usb_out_buffer: **
Ponteiro para o buffer de memoria que armazena os dados enviados para a smartlamp

** strlen(usb_out_buffer): **
Define o tamanho dos dados a serem transmitidos

** &actual_size: **
 Após a execução, o kernel salvará em actual_size o número real de bytes que a smartlamp conseguiu receber.

**1000:**
Define o timeout de 1 segundo (1000 milisegundos). Se não houver resposta dentro desse prazo, a operação retonara uma mensagem de erro.

#  2. Código completo da função usb_write_serial implementada.
<img width="851" height="448" alt="image" src="https://github.com/user-attachments/assets/97d8d47d-a22a-426b-9ad3-1e7e5c33ea01" />


# 3. Explique o formato do comando enviado e por que o caractere '\n' é necessário.
%s - representa o nome do comando (SET_LED)
%d - representa o parametro numerico (ex: 100)
\n - representa a quebra de linha 

O caractere "\n" é necessário porque o dispositivo lê os dados da Serial linha por linha. 

# Inclua um print da saída completa do dmesg mostrando todas as mensagens do driver.
<img width="512" height="370" alt="image" src="https://github.com/user-attachments/assets/9a358be8-ccaa-42d7-9e6a-20615b024767" />


Listar as dificuldades encontradas e as soluções aplicadas.

Enumerar as contribuições de cada integrante