
---

# IoT - Parte 1: Infraestrutura e Conectividade Local

## Visão Geral

Este documento descreve a primeira etapa da implementação de um sistema IoT utilizando Arduino e Ethernet Shield. O objetivo principal é estabelecer uma rede privada onde o hardware possa ser identificado e acessado de forma consistente por outros dispositivos na mesma rede local.

---

## Componentes Necessários

* Microcontrolador Arduino (Uno ou Mega)
* Ethernet Shield (W5100 ou W5500)
* Roteador Wireless com portas LAN disponíveis
* Cabos de rede categoria 5e ou superior (RJ45)
* Cabo USB para comunicação e alimentação do Arduino

---

## Etapas de Configuração

### 1. Preparação do Hardware

* Acople o Ethernet Shield sobre a placa Arduino, alinhando cuidadosamente os pinos para evitar danos.
* Conecte o cabo de rede na porta RJ45 do Shield e a outra extremidade em uma das portas LAN do roteador.
* Conecte o Arduino ao computador via USB para o carregamento do código.

### 2. Configuração de Rede no Roteador

Para garantir a comunicação contínua, é necessário que o Arduino possua um endereço IP fixo dentro da sub-rede.

* Acesse a página de administração do seu roteador (geralmente via navegador no endereço do Gateway Padrão).
* Localize a seção de DHCP ou Configurações de LAN.
* Utilize a função de Reserva de Endereço IP (Address Reservation).
* Vincule o Endereço MAC do seu Ethernet Shield a um IP específico (Exemplo: `192.168.1.50`).

### 3. Implementação do Firmware

O código a seguir inicializa o hardware de rede. Certifique-se de que o IP definido no código seja o mesmo reservado no roteador.

```cpp
#include <SPI.h>
#include <Ethernet.h>

// Endereço MAC (verifique o adesivo no seu shield)
byte mac[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };  

// Endereço IP reservado no roteador
IPAddress ip(192, 168, 1, 50); 

void setup() {
  Serial.begin(9600);
  
  // Inicializa o shield com as configurações definidas
  Ethernet.begin(mac, ip);
  
  Serial.print("Servidor iniciado no IP: ");
  Serial.println(Ethernet.localIP());
}

void loop() {
  // A lógica de controle será implementada na Parte 2
}

```

---

## Protocolo de Testes

### Teste de Comunicação via Computador

1. No computador conectado ao mesmo roteador, abra o Prompt de Comando (CMD) ou Terminal.
2. Execute o comando: `ping 192.168.1.50` (substitua pelo IP configurado).
3. Verifique se há resposta dos pacotes. O sucesso é indicado por "0% de perda".

### Teste de Comunicação via Dispositivo Móvel

1. Conecte o smartphone à rede Wi-Fi do roteador utilizado.
2. Utilize um aplicativo de diagnóstico de rede (como o Ping ou similares).
3. Realize o disparo de pacotes para o IP do Arduino.
4. Confirme se a latência e a recepção de pacotes estão operacionais.

---

## Observações Técnicas

> Caso o dispositivo não responda ao comando de ping, verifique se o firewall do roteador está bloqueando comunicações ICMP internas ou se o cabo de rede está devidamente crimpado e conectado.

---

## Foto do equipamento