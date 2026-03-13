Aula 2: Criando um Servidor Web com Arduino 🌐
Nesta aula, analisaremos como transformar o Arduino em um servidor capaz de hospedar uma página HTML real. O código utiliza o Ethernet Shield para estabelecer a conexão de rede.

📝 O Código Fonte
C++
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
🔍 Explicação Detalhada
1. Bibliotecas e Comunicação
SPI.h: Gerencia a comunicação entre o Arduino e o chip de rede.

Ethernet.h: Permite que o Arduino fale a "língua" da internet (protocolos TCP/IP).

mac[6]: Define o identificador único do hardware na rede local.

2. Gerenciamento de Memória (PROGMEM)
O Arduino Uno possui apenas 2 KB de SRAM. Strings longas (como um código HTML) podem esgotar essa memória rapidamente.

PROGMEM: Armazena a string da página na memória Flash (onde o código é gravado), que é muito maior (32 KB).

(__FlashStringHelper*): É o "tradutor" que diz ao Arduino como ler esse texto lá da memória Flash na hora de enviar para o cliente.

3. O Protocolo HTTP
Quando você digita o IP do Arduino no navegador, o Arduino precisa responder seguindo regras mundiais:

Status 200 OK: Diz ao navegador "Eu existo e tenho o que você pediu".

Content-Type: Avisa que o que vem a seguir é um código text/html.

Linha em branco (client.println()): No protocolo HTTP, o cabeçalho termina obrigatoriamente com uma linha vazia antes de começar o conteúdo da página.

4. Ciclo de Vida da Conexão
O servidor fica em espera (server.available()).

O cliente (seu PC/Celular) faz o pedido.

O Arduino envia os dados.

A conexão é fechada (client.stop()) para liberar o servidor para o próximo acesso.

💡 Dica de Aula
Para testar: Após carregar o código, abra o Monitor Serial. O Arduino imprimirá o endereço IP que ele recebeu da rede. Digite esse IP na barra de endereços do seu navegador Chrome ou Firefox para ver a página "Hello Arduino".

Quer que eu prepare um exercício prático ou uma lista de perguntas sobre este código para os alunos?