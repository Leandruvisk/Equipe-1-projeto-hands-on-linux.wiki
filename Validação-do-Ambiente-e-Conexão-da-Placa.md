Para iniciar o atividade foi necessário iniciar a IDE arduino e conectar o dispositivo ESP32 via USB na máquina de desenvolvimento host. Após realizar a conexão via cabo, a IDE imediatamente reconheceu que um dispotivo embarcado havia sido conectado a máquina, sendo necessário apenas trocar o target de dispositvo para o ESP32 Dev Module. Então seguindo instruções da atividade 1.1 comecei a codificiar o primeiro programa "Hello, world!", para validar o ambiente e conexão com a placa. 

Ao terminar as etapas básicas de configuração, carreguei o programa para a placa de desenvolvimento e abri o terminal de output ttyUSB0 para verificar se a mensagem "SmartLamp Conectado!" estava sendo imprimida no terminal. 

<img width="960" height="540" alt="Screenshot_20260511_200018" src="https://github.com/user-attachments/assets/60ffb115-ad49-464d-b070-bdaefeb62535" />

Não houveram grandes dificuldades em executar essa tarefa, sendo apenas necessário ter conhecimentos básicos de desenvolvimento com arduino. Com o único impedimento tendo sido que esqueci de trocar o target de compilação para o ESP32, com o terminal de debug imprimindo uma mensagem de erro dizendo que o dispositivo conectado não estava sendo reconhecido.
