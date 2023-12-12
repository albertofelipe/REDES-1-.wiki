## Antes de iniciar, é preciso saber:

- A rede deverá ter endereços LAN das três classes:
  - Rede 1: 10 computadores, Classe A
  - Rede 2: 10 computadores, Classe B
  - Rede 3: 5 computadores, Classe C

- Interligar as redes com 2 HUB's e 3 Switch's, obrigatoriamente

## Overview

| **CLASSE A** | **CLASSE B** | **CLASSE C** |
|---|---|---|
|![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/597375ed-742f-4574-8997-2db39f227aa6)|![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/114729e0-370f-4068-9221-f27c002a01dc)| ![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/d0db802d-e731-4509-bbab-82ca26b348a5)

| **INFRA COMPLETA** |
|---|
|
![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/3f6b2d0e-97f8-4168-a270-4edbc4441278)
|

### Características Comuns Entre as Redes

- Para interligar as 3 redes, utilizei o Router 2911, que dispõe de 3 entradas GigabitEthernet. Esse equipamento foi escolhido para otimizar e melhorar a velocidade e qualidade de comunicação entre as redes.
- Desde a concepção do projeto, sempre pensei em usar IPs comuns aos usuários para configurar os computadores. 
- Em toda a execução do projeto, a topologia estrela foi a escolhida, diante da sua facilidade de aplicação e também devido à utilização de Switches e Hubs.
- Buscando uma melhor organização e padronização, cada computador foi nomeado com a numeração do seu Host na rede.
- Nas duas redes de 10 computadores, foi utilizado um Switch e um Hub, sendo cada um interligando 5 computadores através de cabos FastEthernet comuns. Para interligá-los foi utilizado o cabo par trançado, visto que suas funções são as mesmas (mesmo que desempenhem de forma diferente).
- Na rede de Classe B foi utilizado apenas um Switch, que interligou os computadores através de cabos FastEthernet.

### Configuração de IPs de rede
- Classe A - IP de rede 120.x.x.x.

- Classe B - IP de rede 172.16.x.x

- Rede de Classe C - IP de rede 192.168.0.x

### Configuração de Gateways de rede

- Classe A - 120.255.255.254

- Classe B - 172.16.255.254

- Classe C - 192.168.0.254

# Testes!!!

## Simulação

### Computadores da mesma rede
- Foi observado que envio simultâneo de pacotes ICMP entre computadores de uma mesma rede de forma simultânea era muito impreciso e não tinha um padrão de entrega:

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/5ea10bf7-cca9-439b-aae4-3a96ddd40be8)


Isso se deve principalmente ao fato de HUBs serem muito propícios à colisões, visto que eles não sabem lidar com tráfego intenso de dados. 
Entretanto o envio de pacotes entre os computadores do Switch foi um sucesso:

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/b2fb8dd2-a4cc-4ec8-ac66-d34e1265ee0e)

Esse padrão se repetiu por todas as LANs.

### Computadores de redes diferentes

- Aqui, foi observado que algumas vezes o envio de pacotes ICMP de um computador para outro na primeira vez incorria em erro, mas em envios seguintes não. 

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/cbdca814-ef51-44cd-ac1d-05397d86fc57)

Agora o mesmo teste em um instante após:

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/aa9432bf-5f2f-4d47-9ae6-9b0f10a5e3ec)

- A medida que mais pacotes eram enviados, menos falhas eram constatadas e o Router lidava melhor com tráfego.

## Teste de Ping

- Com exceção à rede de classe B, foi observado que todos os testes de ping foram realizados com sucesso, sem perda de pacotes. 
- Além disso, por estarem na mesma rede, a comunicação ocorreu muito rápida entre os terminais.

Enviando somente 1 (Classe A):

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/15968e34-c4bb-4eb2-8668-39d8d23d51a1)

Enviando 2 (Classe B):

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/a23a8e85-5102-41d7-8d1e-72977afe2cba)


Enviando 4 (Classe C):

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/28a41dc4-1b35-42f6-b654-d499bb22f318)



