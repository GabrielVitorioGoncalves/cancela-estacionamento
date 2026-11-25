# Registro do uso de inteligência artificial

**Ferramenta:** Claude (Anthropic), pelo site/app claude.ai, numa única conversa entre 11/11 e 25/11.

**Como verificamos o que a IA entregou:** gravando no ESP32 e testando na montagem, olhando o Monitor Serial e o dashboard. Cada vez que algo não funcionava, mandamos o erro ou fotos e pedimos a correção.

Os trechos entre aspas são os pedidos como escrevemos. Os campos marcados com [completar] precisam ser preenchidos pela equipe.

---

### 1. Código inicial do dispositivo — 11/11

- **Para que:** gerar o firmware do ESP32 a partir do circuito que montamos no Tinkercad.
- **Pedido:** "Com base nessa imagem monte o código desse projeto, que será uma cancela de estacionamento com dashboard quantas vagas de estacionamento tem livre ainda. [...] Única diferença é que nosso sensor é de obstáculo de infravermelho. Especifique em que ponto do ESP vai cada componente. Dê prioridade para o código funcionar, depois prioridade para o dashboard."
- **Aceitamos:** a lógica da cancela com dois sensores (a ordem dos sensores diz se é entrada ou saída), a pinagem (GPIO 27, 26, 13, 18 e 19) e o painel local servido pelo próprio ESP32.
- **Rejeitamos:** [completar — ex.: a versão para Arduino UNO/Tinkercad, se não foi usada].
- **Mudamos depois:** [completar].

### 2. Erros de compilação e de gravação — 11/11

- **Para que:** resolver os erros `ESP32Servo.h: No such file or directory` e `Write timeout` ao gravar.
- **Pedido:** colamos as mensagens de erro da Arduino IDE.
- **Aceitamos:** instalar a biblioteca ESP32Servo; a lista de verificação para o upload (porta COM, cabo, driver, botão BOOT).
- **O que resolveu o upload:** [completar].

### 3. Dashboard local parado em "conectando" — 11/11

- **Para que:** o painel abria, mas não mostrava dados.
- **Pedido:** mandamos prints da tela, inclusive o erro "Private field '#line' must be declared".
- **O que aconteceu:** o problema estava no código gerado pela IA. A Arduino IDE inseria linhas de C no meio do JavaScript da página, que estava escrita dentro do `.ino`. A primeira correção (mover a página para `pagina.h`) não resolveu. A segunda (guardar a página compactada em gzip, como bytes) resolveu.
- **Aceitamos:** a segunda correção.
- **Rejeitamos:** a primeira, que não funcionou.

### 4. Sensores e motor que não respondiam — 11/11 e 18/11

- **Para que:** os sensores não acionavam a cancela e depois o servo não se mexia.
- **Pedido:** mandamos fotos da montagem e perguntamos "será que conectamos errado? Quais são as possibilidades?" e "o motor não tá funcionando, em que porta ele deveria estar?".
- **Aceitamos:** a lista de causas (alimentação dos sensores, GND em comum, pino errado, sensibilidade) e a explicação de que o GND do Arduino e o do ESP32 precisam estar ligados.
- **Mudamos por conta própria:** alimentamos o servo pelo 5V de um Arduino UNO, porque pelo ESP32 não havia corrente suficiente. O sinal continuou no GPIO 13 do ESP32.
- **O que era o problema dos sensores:** [completar].

### 5. Escolha do broker MQTT — 18/11

- **Para que:** integrar MQTT e acessar o sistema de outro aparelho, em outra rede.
- **Pedido:** "Precisamos integrar um MQTT nesse projeto ainda para ficar completo, o que podemos fazer?" e depois "ele quer uma IoT que possamos usar de outro dispositivo que não esteja na mesma rede".
- **O que a IA sugeriu:** três caminhos — só publicar no broker público da HiveMQ, usar a HiveMQ junto com a Adafruit IO, ou instalar o Mosquitto.
- **Testamos:** o broker público da HiveMQ com o cliente WebSocket deles.
- **Rejeitamos:** o broker público da HiveMQ como solução final, porque não guarda histórico e qualquer pessoa pode ler e escrever nos tópicos. Também não usamos o Mosquitto, porque o computador precisaria ficar ligado e acessível de fora.
- **Aceitamos:** a Adafruit IO, e a adaptação do firmware para ela (feeds `vagas-livres`, `cancela`, `eventos` e o comando `abrir-cancela`, com limite de 25 mensagens por minuto).

### 6. Painel online — 18/11

- **Para que:** a IA propôs uma página na internet com o mesmo visual do painel local, lendo os dados da Adafruit IO.
- **Rejeitamos:** usamos o dashboard da própria Adafruit IO, que já tem o botão de comando e funciona com login.

### 7. Estudo do código — 25/11

- **Para que:** preparar a equipe para as perguntas da apresentação.
- **Pedido:** "Agora devemos estudar o código porque o professor irá fazer perguntas."
- **Aceitamos:** um guia com a explicação de cada parte do código, diagramas e perguntas prováveis com respostas.

### 8. Revisão contra o enunciado da atividade — 25/11

- **Para que:** conferir o que faltava para a entrega.
- **Pedido:** colamos o enunciado e perguntamos "o que tu acha que falta".
- **O que a IA apontou e fez:** separar a senha do Wi-Fi e a chave da Adafruit num `config.h` (com um `config.example.h` sem segredos); fazer o ESP32 voltar a tentar o Wi-Fi mesmo depois de entrar no modo AP; publicar o estado da cancela como texto (`aberta`/`fechada`); registrar as quedas de Wi-Fi e do broker como eventos; escrever o README, o diagrama e este rascunho de registro.
- **Aceitamos:** [completar].
- **Rejeitamos ou mudamos:** [completar].
