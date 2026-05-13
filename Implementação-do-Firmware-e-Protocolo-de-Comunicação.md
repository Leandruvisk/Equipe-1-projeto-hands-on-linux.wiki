O projeto SmartLamp tem como objetivo desenvolver um sistema de iluminação inteligente utilizando o microcontrolador ESP32, um LED e um sensor LDR (Light Dependent Resistor). O sistema permite controlar a intensidade do LED via comunicação serial e ajustar automaticamente o funcionamento da lâmpada de acordo com a luminosidade ambiente detectada pelo sensor.

A comunicação é realizada através do Monitor Serial da IDE Arduino, permitindo enviar comandos para configurar e consultar parâmetros do sistema. 

Funcionamento do Sistema
O ESP32 recebe comandos enviados pela porta serial e executa ações relacionadas ao controle do LED e leitura do sensor LDR.Os principais comandos implementados foram:
SET_LED X | Define intensidade do LED entre 0 e 100
GET_LED | Retorna intensidade atual do LED
GET_LDR | Retorna leitura atual do sensor LDR
SET_THRESHOLD X | Define limite de luminosidade
GET_THRESHOLD | Retorna o threshold configurado

O sistema também envia automaticamente mensagens periódicas contendo a leitura do sensor LDR a cada 2 segundos utilizando a função millis(), evitando o uso de delay().


Normalizaçào foi feita utilizando as funções ldrGetValue() e ledUpdate(). Na função ledUpdate foi usada a logica de ¨ledValue*255/100¨ isso foi necessario para passar os valores normalizados de 0-100 para 0-255 para acionamento do led, e na função ledUpdate ldrGetValue foi usada a logica de ¨ldr_read_data = (ldr_read_data*100/4095)¨, isso para passar os valores de 0-4095 para 0-100.


As dificuldades encontradas e as soluções aplicadas, foram mais na logica de pwm do led, para quando passar do thresshold ele acender de acordo com o nivel estipulado e tambem no uso de outro adc visto que o lado de 3.3V estava oposto ao lado com mais facilidade de uso aos ADCs da ESP32.

CODIGO FONTE:

#define ledPin 4
#define ldrPin 2

#define ldrMax 200
int ledValue;
int led_threshold = 0;

uint32_t last_tick = 0;

void setup() {
    Serial.begin(9600);
    
    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);
    
    Serial.printf("SmartLamp Initialized.\n");
    last_tick = millis();

}

// Função loop será executada infinitamente pelo ESP32
void loop() {
    
    if (Serial.available() > 0) {
      last_tick = millis();
      String dadoRecebido = Serial.readString();
      Serial.print("Voce digitou: ");
      Serial.println(dadoRecebido);
    
      processCommand(dadoRecebido);
    }
    ledUpdate();
    periodic_message();
    //Obtenha os comandos enviados pela serial 
    //e processe-os com a função processCommand
}


void processCommand(String command) {
    // compare o comando com os comandos possíveis e execute a ação correspondente      
    if (command.substring(0, sizeof("SET_LED") - 1) == "SET_LED") {
        String string_valor_led = command.substring(sizeof("SET_LED"));
        int int_valor_led = string_valor_led.toInt();
    
        if (int_valor_led > 0 && int_valor_led <= 100) {
          ledValue = int_valor_led;
          Serial.println("RES SET_LED 1");
        } else {
          Serial.println("RES SET_LED -1");
        }
    }
    else if(command.substring(0, sizeof("GET_LED") - 1) == "GET_LED"){
      Serial.print("RES GET_LED ");
      Serial.println(ledValue);
    }
    else if(command.substring(0, sizeof("GET_LDR") - 1) == "GET_LDR"){
      int ldr_read_data = ldrGetValue();
      Serial.print("RES GET_LDR ");
      Serial.println(ldr_read_data);
    }
    else if (command.substring(0, sizeof("SET_THRESHOLD") - 1) == "SET_THRESHOLD") {
        String string_valor_threshold = command.substring(sizeof("SET_THRESHOLD"));
        int int_valor_threshold = string_valor_threshold.toInt();
    
        if (int_valor_threshold > 0 && int_valor_threshold <= 100) {
          led_threshold = int_valor_threshold;
          Serial.print("RES SET_THRESHOLD ");
          Serial.println(led_threshold);
        } else {
          Serial.println("ERR Unknown command");
        }
    }
    else if(command.substring(0, sizeof("GET_THRESHOLD") - 1) == "GET_THRESHOLD"){
      Serial.print("RES GET_THRESHOLD ");
      Serial.println(led_threshold);
    }
    else{
      Serial.print("ERR Unknown command");
    }
}

// Função para atualizar o valor do LED
void ledUpdate() {
    // Valor deve convertar o valor recebido pelo comando SET_LED para 0 e 255
    // Normalize o valor do LED antes de enviar para a porta correspondente
    if(ldrGetValue() > led_threshold){
      analogWrite(ledPin, 0);
    }
    else{
      int ledValue_normalizated = ledValue*255/100;
      analogWrite(ledPin, ledValue_normalizated);
    }
}

// Função para ler o valor do LDR
int ldrGetValue() {
  int ldr_read_data = analogRead(ldrPin);
  ldr_read_data = (ldr_read_data*100/4095);
  return ldr_read_data;
}

void periodic_message(){
  if(millis() - last_tick >= 2000){
    last_tick = millis();
    Serial.print("RES GET_LDR ");
    Serial.println(ldrGetValue());
  }
}

EVIDENCI
<img width="2050" height="1166" alt="Screenshot_20260513_195737" src="https://github.com/user-attachments/assets/b1b3b8c0-6f10-4afc-a9d3-656788059543" />
AS

<img width="1920" height="1080" alt="Screenshot_20260513_183912 (1)" src="https://github.com/user-attachments/assets/839d93b5-0fbe-45c3-8270-d962d0de4dee" />

