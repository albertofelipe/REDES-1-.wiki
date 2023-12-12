## Requisitos de Rede
- Adicionar 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede.
- Adicionar 2 roteadores WiFi.

- Dos 20 computadores, 15 são computadores convencionais e serão de Classe A e 5 são notebooks com conexão WiFi de Classe B.
- Interligar as redes com 2 HUB's e 3 Switch's, obrigatoriamente

## Overview

| **CLASSE A** | **CLASSE B** |
|---|---|
|![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/630601c3-39cb-4635-87cf-de3cf54ced3a) | ![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/7fe85217-cc4d-42db-aa48-e64b2c267e40)

| **INFRA SEGUNDO PROJETO** |
|---|
![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/4cd75bbf-c654-4fe2-8571-41a057c03fe5)

| **INFRA CONEXÃO PROJETO COMPLETO** |
|---|
![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/1300dac4-09a5-46a6-a02f-07c7d2e90f24)

### Características Comuns Entre as Redes

- Para interligar as 2 redes, utilizei o Router 2911, que dispõe de 3 entradas GigabitEthernet. Esse equipamento foi escolhido para otimizar e melhorar a velocidade e qualidade de comunicação entre as redes. 
  - O cabo utilizado foi o serial DTE (Data Terminal Equipment), muito utilizado nesse cenário. A utilização dele se deve à simplicidade de configuração, Compatibilidade com Padrões de Comunicação Serial e a Facilidade de Diagnóstico.
  - Aqui foi configurado um IP Padrão de comunicação entre os Routers, sendo ele o 200.100.10.x.
  - Além disso, para permitir a troca de informações sobre rotas e atualizar tabelas de roteamento entre as redes, foi utilizado o Protocolo de Informação de Roteamento (RIP, do inglês Routing Information Protocol) com os IPs padrão das duas redes.
- Desde a concepção do projeto, sempre pensei em usar IPs comuns aos usuários para configurar os computadores. 
- Em toda a execução do projeto, a topologia estrela foi a escolhida, diante da sua facilidade de aplicação e também devido à utilização de Switches e Hubs.
- Buscando uma melhor organização e padronização, cada computador foi nomeado com a numeração do seu Host na rede.
- Na rede de 15 computadores, foi utilizado um Servidor DHCP para distribuir endereços de rede entre os computadores de forma automática, além disso, foi utilizado um switch para intermediar a comunicação entre esses computadores. Foram interligados cada um através de cabos FastEthernet comuns.
- Na rede de Classe B foram utilizados dois roteadores wireless.

### Configuração de IPs de rede
- Classe A - IP de rede 121.x.x.x.

- Classe B - IP de rede 172.17.x.x

### Configuração de Gateways de rede

- Classe A - 121.255.255.254

- Classe B - 172.17.255.254

# Testes!!!

## Simulação

### Computadores da mesma rede
- Foi observado que envio simultâneo de pacotes ICMP entre computadores de uma mesma rede de forma simultânea foi muito bem controlado pelo switch, mesmo com tráfego alto:

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/12f564a1-ebba-43dd-9251-9eced947136e)

Esse padrão se repetiu pelas duas LANs.

### Computadores de redes diferentes

- Foi observado que envio simultâneo de pacotes ICMP entre computadores de redes diferentes foi muito bem controlado e não incorreu em erros com tráfego baixo, mas com tráfego alto foi possível constatar alguns erros de comunicação: 

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/9299e428-30f0-4340-9715-9dc8901be79b)


## Teste de Ping

- Foi observado que, nas duas redes, todos os testes de ping foram realizados com sucesso, sem perda de pacotes. 
- Além disso, por estarem na mesma rede, a comunicação ocorreu muito rápida entre os terminais.

Enviando somente 1 (Classe A):

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/8ab04e72-88ae-4827-9676-b9deeac46b62)

Enviando 1 (Classe B):

![image](https://github.com/albertofelipe/REDES-1-/assets/96255866/3e74e6c8-5efa-4341-9d5e-50f9923b60f4)



