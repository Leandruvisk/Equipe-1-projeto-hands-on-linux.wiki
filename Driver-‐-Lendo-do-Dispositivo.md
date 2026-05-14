Implementação de Leitura Síncrona do Dispositivo 

### Necessidade do uso de Buffer

É estritamente necessário utilizar um buffer (`recv_line`) para acumular os dados recebidos porque as mensagens enviadas pela porta serial podem chegar fragmentadas. Os pacotes podem ser recebidos byte a byte ou divididos em pequenos blocos (por exemplo: "RES GE", depois "T_LDR", depois " 450\n") e por saber que todo o valor recebido vai ser um vetor de char independente do tamanho, podemos usar um loop para acumular os dados fragmentados em um só buffer. Se tentássemos processar cada leitura individualmente de forma isolada, a informação ficaria incompleta e o comando não faria sentido.

### Detecção do Final da Mensagem

Para identificar que uma mensagem completa foi recebida, nosso código inspeciona cada caractere que chega. O caractere de quebra de linha `\n` é de extrema importância porque atua como o marcador oficial de final de mensagem do firmware. Quando o loop detecta esse caractere, sabemos que a linha inteira de dados foi acumulada no buffer de leitura e está pronta para ser processada.

### Implementação da Função `usb_read_serial`

Abaixo está o trecho completo da função desenvolvida, seguindo a lógica de limpeza de buffer, recepção contínua e processamento de caracteres:

```c
static int usb_read_serial(void) {
    int ret, actual_size;
    int recv_size = 0;  
    int i;
    int value = -1;

    printk(KERN_INFO "SmartLamp: Aguardando resposta do dispositivo...\n");

    // Limpa o buffer para evitar lixo de memória de leituras anteriores
    memset(recv_line, 0, MAX_RECV_LINE);

    // Loop para continuar lendo até encontrar '\n' ou encher o buffer
    while (recv_size < MAX_RECV_LINE - 1) {
        
        // Lê os dados através do usb_rcvbulkpipe e joga no buffer intermediário usb_in_buffer
        ret = usb_bulk_msg(smartlamp_device, usb_rcvbulkpipe(smartlamp_device, usb_in),
                           usb_in_buffer, usb_max_size, &actual_size, 2000);

        if (ret < 0) {
            printk(KERN_ERR "SmartLamp: Erro ao ler dados da USB (código %d)\n", ret);
            return -1;
        }

        // Itera sobre o tamanho real dos dados recebidos nesta fragmentação
        for (i = 0; i < actual_size; i++) {
            
            // Acumula no recv_line byte a byte
            recv_line[recv_size] = usb_in_buffer[i];
            recv_size++;

            // Verifica se o caractere recebido é '\n' para sair do loop
            if (usb_in_buffer[i] == '\n') {
                recv_line[recv_size] = '\0'; // Adiciona '\0' ao final para formar uma string C válida
                printk(KERN_INFO "SmartLamp: Linha completa recebida: %s", recv_line); // Imprime a linha com printk

                // Extrai o valor numérico da resposta
                sscanf(recv_line, "RES GET_LDR %d", &value);
                
                return value; // Retorna o valor numérico
            }
        }
    }

    return -1;
}

```

### Extração do Valor Numérico

Após a formação da string completa em `recv_line`, a extração do valor numérico (ex: extrair `450` de `"RES GET_LDR 450\n"`) é realizada utilizando a função da biblioteca padrão `sscanf`. O `sscanf` varre a string utilizando o padrão de formatação predefinido `RES GET_LDR %d`, ignorando o texto e atribuindo o número encontrado à variável inteira correspondente que é posteriormente retornada.

### Dificuldades Encontradas e Soluções

* **Fragmentação de Dados:** O principal desafio do dispositivo foi a fragmentação de pacotes na comunicação USB. A solução aplicada foi criar um loop que salva o estado atual do `recv_size` (buffer geral) e varre o `usb_in_buffer` (buffer intermediário) caractere por caractere, garantindo que o array de destino só seja considerado finalizado na exata iteração em que o caractere de quebra de linha `\n` seja encontrado.


* **Tratamento de Strings C:** Lidar com os caracteres exigiu o cuidado extra de limpar totalmente o `recv_line` no início da rotina com zeros, e de injetar um caractere nulo explícito (`\0`) logo após o `\n` para que funções nativas, como `printk` e o próprio `sscanf`, não lessem lixo de memória adjacente.

### Contribuições

* **João:** Implementação da lógica de zerar buffer, construção do laço de controle e iteração byte a byte, extração do valor final via `sscanf` e formatação do relatório.

---