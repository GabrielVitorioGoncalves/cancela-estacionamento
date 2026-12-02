# Cancela de estacionamento com MQTT

Sistema IoT que controla a cancela de um estacionamento de 4 vagas. Dois sensores infravermelhos descobrem se um carro está entrando ou saindo, o ESP32 levanta o braço da cancela com um servo e conta as vagas livres. Os dados vão por MQTT até um dashboard que abre em qualquer rede, e o dashboard tem um botão que abre a cancela de longe.

**Equipe:**

| Integrante | O que fez |
| --- | --- |
| Gabriel Vitorio | programação do ESP32: lógica da cancela, sensores e servo |
| Lucas Leal de Oliveira | montagem do circuito: sensores, servo, LEDs e alimentação |
| Yuri Arins | MQTT e Adafruit IO: feeds, dashboard e testes de comunicação |
| Vinicius Henrique | documentação: README, diagrama, registro de IA e vídeo |

## Diagrama

![Caminho das mensagens MQTT](docs/diagrama.png)

| Tópico | Quem publica | Quem assina | Conteúdo |
| --- | --- | --- | --- |
| `<usuario>/feeds/vagas-livres` | ESP32 | dashboard | número de 0 a 4, enviado quando muda |
| `<usuario>/feeds/cancela` | ESP32 | dashboard | `aberta` ou `fechada`, enviado quando muda |
| `<usuario>/feeds/eventos` | ESP32 | dashboard | texto, por exemplo `Entrou um carro`, `Lotado, entrada bloqueada`, `Wi-Fi caiu, tentando reconectar` |
| `<usuario>/feeds/abrir-cancela` | dashboard (botão) | ESP32 | `1` abre a cancela por 6 segundos |

## Broker escolhido: Adafruit IO

Usamos o broker MQTT da Adafruit IO (`io.adafruit.com`, porta 1883), no plano gratuito.

- **Funciona de qualquer rede.** O broker fica na internet, então o ESP32 e o celular só precisam de conexão. Com o Mosquitto rodando num computador da rede local, seria preciso deixar esse computador ligado e abrir porta no roteador para acessar de fora.
- **Tem login.** Cada conexão usa usuário e chave, e o tópico do comando fica privado: só quem tem a conta abre a cancela.
- **Guarda o histórico.** Cada valor fica salvo com data e hora por 30 dias e pode ser baixado em CSV.
- **Já tem dashboard.** Os blocos (medidor, texto, lista, botão) assinam e publicam nos tópicos, sem precisar hospedar uma página.

Limites que levamos em conta: o plano gratuito aceita 30 mensagens por minuto (o código para em 25), as mensagens usam QoS 0, e a porta 1883 não é criptografada (a 8883 seria a opção com TLS).

## Materiais

- ESP32 DevKit V1 (ESP32-WROOM-32)
- 2 sensores infravermelhos de obstáculo FC-51
- 1 servo SG90
- 1 LED verde, 1 LED vermelho e 2 resistores de 220 Ω
- Protoboard, jumpers e cabo micro-USB
- Fonte de 5 V para o servo (usamos o 5V de um Arduino UNO)

## Ligações

| Componente | Ligação | ESP32 |
| --- | --- | --- |
| Sensor IR do lado da rua | VCC no 3V3, GND no GND | OUT no GPIO 27 |
| Sensor IR do lado do pátio | VCC no 3V3, GND no GND | OUT no GPIO 26 |
| Servo SG90 | vermelho no 5V, marrom no GND | laranja no GPIO 13 |
| LED verde | resistor de 220 Ω, cátodo no GND | GPIO 18 |
| LED vermelho | resistor de 220 Ω, cátodo no GND | GPIO 19 |

- Os sensores vão no **3V3**: o sinal deles sai com a tensão de alimentação, e o ESP32 aceita no máximo 3,3 V nos pinos.
- Se o servo for alimentado por outra placa ou fonte, o **GND dela precisa estar ligado ao GND do ESP32**. Sem isso o servo não entende o sinal.
- Os sensores ficam um de cada lado da cancela: `RUA → [sensor GPIO 27] → CANCELA → [sensor GPIO 26] → PÁTIO`.

## Passo a passo

1. **Arduino IDE.** Em *File → Preferences → Additional boards manager URLs*, coloque `https://espressif.github.io/arduino-esp32/package_esp32_index.json`. Em *Boards Manager*, instale **esp32** (Espressif). Em *Library Manager*, instale **ESP32Servo** (Kevin Harrington) e **PubSubClient** (Nick O'Leary).
2. **Adafruit IO.** Crie uma conta em io.adafruit.com. Clique no ícone da chave amarela e anote o *Username* e a *Active Key*.
3. **Configuração.** Na pasta `cancela_esp32`, copie `config.example.h` para `config.h` e preencha o nome e a senha do Wi-Fi, o usuário e a chave da Adafruit. O `config.h` não vai para o repositório.
4. **Montagem.** Ligue os componentes como na tabela de ligações.
5. **Gravação.** Abra `cancela_esp32/cancela_esp32.ino`, escolha a placa *ESP32 Dev Module* e a porta COM, e grave. No Monitor Serial (115200) deve aparecer `MQTT conectado na Adafruit IO`.
6. **Feeds.** Em *Feeds*, na Adafruit IO, aparecem sozinhos `vagas-livres`, `cancela` e `eventos`. Crie à mão o feed `abrir-cancela` (botão **+**, nome exatamente esse) e deixe-o privado. Depois aperte o botão **EN** do ESP32 para ele assinar o feed novo.
7. **Dashboard.** Em *Dashboards → New Dashboard*, crie os blocos:

    | Bloco | Feed | Configuração |
    | --- | --- | --- |
    | Gauge | `vagas-livres` | mínimo 0, máximo 4 |
    | Text | `cancela` | mostra `aberta` ou `fechada` |
    | Stream | `eventos` | lista o que aconteceu, com horário |
    | Momentary Button | `abrir-cancela` | Button Value `1` |
    | Line Chart (opcional) | `vagas-livres` | histórico do dia |

8. **Teste.** Passe a mão no sensor da rua e depois no do pátio: a cancela abre, fecha e o dashboard mostra 3 vagas livres. Aperte o botão no dashboard: a cancela abre e o bloco Text mostra `aberta`.

O ESP32 também serve um painel local em `http://cancela.local` (ou no IP mostrado no Monitor Serial), que funciona só na mesma rede. O código fonte dele está em `painel_local/dashboard.html`; dentro do `.ino` ele fica compactado em gzip (`PAGINA_GZ`).

## Como funciona

- **Entrada ou saída:** a ordem dos sensores decide. Rua e depois pátio é entrada (uma vaga livre a menos). Pátio e depois rua é saída (uma a mais).
- **Lotado:** com 0 vagas, a cancela não abre para quem chega e o LED vermelho pisca.
- **Desistência:** se a cancela abrir e o carro não passar, ela fecha sozinha depois de 6 s sem contar nada.
- **Debounce:** a leitura de um sensor só vale depois de ficar igual por 80 ms.
- **Sem `delay()` no `loop()`:** sensores, cancela, servidor web e MQTT rodam juntos, usando `millis()`.

## Quedas de Wi-Fi e do broker

O ESP32 reconecta sozinho. A cancela continua funcionando localmente durante a queda, e o que aconteceu nesse tempo chega ao dashboard quando a conexão volta.

| Situação | O que o código faz |
| --- | --- |
| ESP32 liga sem Wi-Fi | depois de 15 s cria a rede `Cancela-ESP32` (painel em `192.168.4.1`) e continua tentando o Wi-Fi a cada 30 s; quando conecta, desliga essa rede |
| Wi-Fi cai com o sistema ligado | registra "Wi-Fi caiu, tentando reconectar" e tenta de novo a cada 30 s |
| Broker cai ou a internet some | registra "Conexão com o broker caiu" e tenta de novo a cada 5 s; ao voltar, assina o comando de novo e reenvia vagas e cancela |

Testes feitos pela equipe:

| Teste | Como fizemos | Resultado esperado | Resultado obtido |
| --- | --- | --- | --- |
| Wi-Fi cai | desligamos o roteador do celular com o sistema ligado | cancela continua funcionando; ao religar, reconecta em até 30 s e o evento aparece no dashboard | V |
| Broker inacessível | deixamos o Wi-Fi ligado, mas desligamos os dados móveis do celular que fazia de roteador | Monitor Serial mostra a falha a cada 5 s; ao religar, as vagas atualizam no dashboard | V |
| ESP32 liga sem Wi-Fi | ligamos o ESP32 com o roteador desligado e depois ligamos o roteador | rede `Cancela-ESP32` aparece; depois de ligar o roteador, conecta sozinho | V |
| Comando pelo dashboard | botão no celular, usando 4G | cancela abre, Text mostra `aberta` e depois `fechada` | V |

## Limitações

- Se o ESP32 reiniciar, a contagem volta para 4 vagas livres. Ela pode ser corrigida pelos botões +1 e −1 do painel local.
- Se dois carros passarem pelos sensores ao mesmo tempo, conta um só.
- QoS 0: uma mensagem pode se perder, mas vagas e cancela são reenviadas sempre que mudam.

## Arquivos

```
cancela_esp32/
  cancela_esp32.ino     código do dispositivo
  config.example.h      configuração de exemplo, sem senhas
  config.h              (local, não vai para o repositório)
painel_local/
  dashboard.html        fonte do painel servido pelo ESP32
docs/
  diagrama.svg / .png   diagrama das mensagens
REGISTRO_IA.md          registro do uso de inteligência artificial
```
