
---

# Arduino IoT: Web Server Control

Este projeto foi desenvolvido durante a Aula 3 de Redes e Infraestrutura. O objetivo é transformar um Arduino equipado com um Shield Ethernet em um servidor web capaz de hospedar uma página HTML e receber comandos via protocolo HTTP para controlar componentes físicos, como um LED.

## Objetivo do Projeto
O Arduino atua como um servidor na rede local. Ao acessar o endereço IP atribuído ao Arduino através de um navegador, o utilizador visualiza uma interface com botões para ligar e desligar um LED remotamente.

## Componentes Utilizados
* Arduino (Uno ou Mega)
* Ethernet Shield (W5100 ou W5500)
* Cabo de Rede (RJ45) conectado a um roteador ou switch
* LED e resistor de 220 Ohms

## Funcionamento do Código

O código baseia-se em três pilares principais:

1. **Protocolo TCP/IP**: O Arduino recebe um endereço MAC e um IP na rede através da biblioteca Ethernet.h.
2. **Protocolo HTTP**: O servidor monitoriza a porta 80. Quando o navegador envia uma requisição GET, o Arduino processa a string para identificar os parâmetros "?led-on" ou "?led-off".
3. **Memória Flash (PROGMEM)**: Para otimizar o uso da memória RAM, o código HTML da página é armazenado na memória Flash do microcontrolador.

### Fluxo de Execução
* **Setup**: Configura a comunicação serial, define o pino do LED como saída e inicializa a conexão de rede.
* **Loop**: 
    * Verifica a existência de um cliente (navegador) a tentar conectar-se.
    * Lê a requisição enviada pelo cliente.
    * Executa a lógica de controle: digitalWrite(led, HIGH) ou LOW.
    * Envia a resposta HTTP 200 (OK) e o conteúdo HTML.
    * Encerra a conexão para libertar o buffer.

---

## Código Fonte

```cpp
/**
 * Arduino IoT Web Server
 * @author Enzo Mesquita
 */

#include <SPI.h>
#include <Ethernet.h>

// Definicao do pino do LED (ajuste conforme a sua montagem)
const int led = 2; 

// Endereco MAC unico para o hardware
byte mac[6] = { 0x90, 0xA2, 0xDA, 0xCD, 0xC8, 0x64 };

// Inicializa o servidor na porta 80 (HTTP)
EthernetServer server(80);

// Documento HTML armazenado na memoria Flash
const char pagina[] PROGMEM = R"HTML(
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Arduino WEB Server</title>
    <style>
        body { font-family: sans-serif; text-align: center; background-color: #f4f4f4; }
        h1 { color: #2c3e50; }
        a { text-decoration: none; font-weight: bold; padding: 15px; width: 80px; 
            display: inline-block; color: white; border-radius: 5px; margin: 10px; }
        .on { background-color: #3498db; }
        .off { background-color: #718c8d; }
    </style>
</head>
<body>
    <h1>Arduino IoT</h1>
    <p>Controle de Dispositivos via Web</p>
    <hr>
    <h2>Status do LED</h2>
    <a href="/?led-on" class="on">ON</a>
    <a href="/?led-off" class="off">OFF</a>
</body>
</html>
)HTML";

void setup() {
  pinMode(led, OUTPUT);
  Serial.begin(9600);
  
  // Inicia a conexao Ethernet e o servidor
  Ethernet.begin(mac);
  server.begin();
  
  Serial.println("Servidor Iniciado");
  Serial.print("Endereço IP: ");
  Serial.println(Ethernet.localIP());
}

void loop() {
  EthernetClient client = server.available();

  if (client) {
    String request = "";
    while (client.connected()) {
      if (client.available()) {
        char c = client.read();
        request += c;

        // Verifica se a requisicao terminou
        if (c == '\n') {
          // Processamento de comandos
          if (request.indexOf("GET /?led-on") >= 0) {
            digitalWrite(led, HIGH);
          } else if (request.indexOf("GET /?led-off") >= 0) {
            digitalWrite(led, LOW);
          }

          // Resposta HTTP padrao
          client.println("HTTP/1.1 200 OK");
          client.println("Content-Type: text/html");
          client.println("Connection: close");
          client.println(); 

          // Entrega da pagina HTML
          client.print((__FlashStringHelper*)pagina);
          break;
        }
      }
    }
    delay(1);
    client.stop();
  }
}
```

---

## Instruções de Uso
1. Realize o upload do código para a placa Arduino.
2. Abra o Monitor Serial para identificar o endereço IP gerado.
3. Certifique-se de que o computador/smartphone está na mesma rede que o Arduino.
4. Insira o endereço IP no navegador para aceder à interface de controle.