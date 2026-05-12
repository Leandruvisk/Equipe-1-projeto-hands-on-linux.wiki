Usando o comando 'lsusb' é possivel encontrar o VendorID e o ProductID que vem separado por ':' apos a lable de ID, por exemplo: "1d6b:0003", sendo o primeiro campo o Vendor e o segundo o Product, para transformar em hexadecimal basta adicionar um "0X" antes do ID

Alterar o blacklist serve para que o driver padrao CP210x USB to UART Bridge VCP nao seja carregado no lugar do nosso driver customizado.
Possivel erro:
- O driver CP210x ja esta carregado, nesse caso devemos remover esse driver antes de inserir o novo driver.

<img width="825" height="276" alt="time_1_driver_1" src="https://github.com/user-attachments/assets/7b7aa6fe-391e-4ad5-94b5-6947d1fdef70" />

