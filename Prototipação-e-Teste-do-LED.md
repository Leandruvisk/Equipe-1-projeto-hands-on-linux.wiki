A tarefa 1.2 consiste em teste do LED, isso consiste em mudar o estado do led para ligado e inverter para desligado isso dentro de um loop infinito.

na tarefa foi utilizado 1 LED, 1 Resistor, 1 protoboard.

A seguir mostra os status do led para os estados de ligado e desligado respectivamente.

<img width="650" height="488" alt="1000069175" src="https://github.com/user-attachments/assets/c0ff8f3c-d9a5-4a3f-9541-eb42e8acc833" />
<img width="650" height="488" alt="20260511_195626" src="https://github.com/user-attachments/assets/379dcee8-f08b-4e10-8531-3abdc98a8e18" />

A maior dificuldade encontrada no projeto foi o nao reconhecimento do esp32 devido a ele estar presente na lista ¨black list¨ do linux, para isso foi necessario comentar o CP102x na lista presente em:/etc/modprobe.d/blacklist.conf


O código-fonte do sketch de teste:

#define PIN_LED 12 //pino usado para acionar led

void setup() {
  pinMode(PIN_LED, OUTPUT); //declaracao do pino como saida
}

void loop() {
  digitalWrite(PIN_LED, 1);   //estado ligado
  delay(2000); //delay de 2 segundo
  digitalWrite(PIN_LED, 0); //estado desligado
  delay(2000); //delay de 2 segundo
}