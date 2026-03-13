/**
 * Arduino Web Server 
 * @author Victor Gabriel 
 */

#include <SPI.h>
#include <Ethernet.h>

// Configuração do endereço físico da placa (MAC Address)
byte mac[6] = { 0x90, 0xA2, 0xDA, 0xCD, 0xC8, 0x64 };

// Inicia o servidor na porta padrão HTTP (80)
EthernetServer server(80);

// Documento HTML armazenado na memória Flash para economizar RAM
const char pagina[] PROGMEM = R"HTML(
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Arduino WEB Server</title>
    <style>
        body {
            font-family: sans-serif;
            text-align: center;
            background-color: #f4f4f4;
        }
        h1 { color: #0073aa; }
    </style>
</head>
<body>
    <h1>Hello Arduino</h1>
    <p>Servidor rodando diretamente do microcontrolador!</p>
</body>
</html>
)HTML";

void setup() {
  Serial.begin(9600);
  
  // Inicializa a conexão Ethernet (tenta obter IP via DHCP)
  Ethernet.begin(mac);
  server.begin();
  
  Serial.println("Arduino web server ");
  Serial.print("IP do Servidor: ");
  Serial.println(Ethernet.localIP());
}

void loop() {
  // Verifica se há um cliente (navegador) tentando se conectar
  EthernetClient client = server.available();

  if (client) {
    // Lê os dados básicos da requisição
    if (client.available()){
      client.read();
    }

    // --- ENVIO DA RESPOSTA HTTP ---
    
    // Cabeçalho de sucesso (Status 200 OK)
    client.println("HTTP/1.1 200 OK");
    client.println("Content-Type: text/html");
    client.println("Connection: close");
    client.println(); // Linha em branco obrigatória após o cabeçalho

    // Envia o corpo da página HTML (buscando do PROGMEM)
    client.println((__FlashStringHelper*)pagina);

    // Pequena pausa e encerramento da conexão
    delay(1); 
    client.stop();
  }
}