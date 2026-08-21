# Sistema de Contagem de Pessoas e Controle de Temperatura com ESP32

## 📋 Descrição do Projeto

Este projeto utiliza um **ESP32** para monitorar a entrada e saída de pessoas em um ambiente, através de dois sensores ultrassônicos (HC-SR04), e simula o ajuste automático da temperatura do ar-condicionado com base na quantidade de pessoas presentes no local. Os dados de temperatura são publicados em tempo real na plataforma **Adafruit IO** via protocolo **MQTT**.

O sistema também conta com armazenamento persistente utilizando o sistema de arquivos **SPIFFS**, garantindo que os contadores de entrada e saída não sejam perdidos em caso de reinicialização do dispositivo.

## ⚙️ Funcionalidades

- **Contagem de pessoas**: Utiliza uma máquina de estados baseada na leitura de dois sensores ultrassônicos (E1 e E2) para identificar corretamente se uma pessoa está entrando ou saindo do ambiente.
- **Simulação de temperatura**: A "temperatura do ar" é ajustada automaticamente conforme o número de pessoas no ambiente aumenta ou diminui.
- **Comunicação MQTT**: Envio dos dados de temperatura para a plataforma Adafruit IO.
- **Persistência de dados (SPIFFS)**: Os contadores de entrada e saída são salvos em arquivos no próprio ESP32, evitando perda de informações após reinicializações.
- **Indicador visual (LED)**: Um LED é acionado a cada evento de entrada ou saída detectado.
- **Sensor DHT22**: Estrutura preparada para leitura de temperatura e umidade ambiente (integração disponível no código).

## 🔧 Componentes Utilizados

| Componente | Função | Pino no ESP32 |
|---|---|---|
| Sensor Ultrassônico 1 (HC-SR04) | Detecção de entrada/saída (E1) | TRIG: 13 / ECHO: 14 |
| Sensor Ultrassônico 2 (HC-SR04) | Detecção de entrada/saída (E2) | TRIG: 26 / ECHO: 18 |
| LED indicador | Sinalização de eventos | 32 |
| Sensor DHT22 | Temperatura e umidade | 15 |
| Módulo WiFi (integrado ao ESP32) | Conexão à internet | — |

## 🖥️ Tecnologias e Bibliotecas

- [Arduino IDE](https://www.arduino.cc/en/software) / [Wokwi](https://wokwi.com/) (simulador utilizado para testes)
- `WiFi.h` — Conexão à rede WiFi
- `PubSubClient.h` — Comunicação MQTT com o Adafruit IO
- `FS.h` e `SPIFFS.h` — Sistema de arquivos para persistência de dados
- `DHTesp.h` — Leitura do sensor DHT22
- `math.h` — Funções matemáticas auxiliares

## 🚀 Como Executar

1. Instale as bibliotecas necessárias na Arduino IDE:
   - PubSubClient
   - DHT sensor library for ESPx (DHTesp)
2. Configure sua rede WiFi nas variáveis `ssid` e `password`.
3. Configure suas credenciais do Adafruit IO nas variáveis `IO_USERNAME` e `IO_KEY`.
4. Faça o upload do código para a placa ESP32 (ou execute a simulação no [Wokwi](https://wokwi.com/)).
5. Monitore os dados através do Serial Monitor e do dashboard do Adafruit IO.

> ⚠️ **Atenção — Segurança:** o código contém uma chave (`IO_KEY`) de acesso ao Adafruit IO diretamente no arquivo-fonte. Para uso real (fora de ambiente de simulação), recomenda-se **não versionar** essa chave publicamente (ex: GitHub) e utilizar variáveis de ambiente, arquivos de configuração ignorados pelo `.gitignore`, ou o recurso de *Secrets* da própria plataforma.

## 📊 Lógica de Contagem

O sistema utiliza uma máquina de estados finita (FSM) com quatro estados possíveis, baseados na combinação das leituras dos dois sensores:

- `E1_0_E2_0`: nenhum sensor ativado (estado de repouso)
- `E1_1_E2_0`: sensor 1 ativado
- `E1_1_E2_1`: ambos os sensores ativados
- `E1_0_E2_1`: sensor 2 ativado

A sequência de transições entre esses estados determina se o movimento detectado corresponde a uma **entrada** ou a uma **saída**, incrementando ou decrementando os respectivos contadores.

## 🔗 Links do Projeto

- **Wokwi completo:** [https://wokwi.com/projects/416647943494703105](https://wokwi.com/projects/416647943494703105)
- **Wokwi com funcionamento dos sensores** (sem SPIFFS e sem Adafruit IO): [https://wokwi.com/projects/416647943494703105](https://wokwi.com/projects/416647943494703105)
- **Slides:** [https://www.canva.com/design/DAGY2BFgrQg/RXA6jQurBibWz9fwSnlTgg/edit](https://www.canva.com/design/DAGY2BFgrQg/RXA6jQurBibWz9fwSnlTgg/edit?utm_content=DAGY2BFgrQg&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

## 🎓 Informações Acadêmicas

Este projeto foi desenvolvido **academicamente, em dupla**, como parte de atividade avaliativa.

**Alunas:**
- Déborah Kelly Macedo de Sousa
- Júlia Lima dos Santos
