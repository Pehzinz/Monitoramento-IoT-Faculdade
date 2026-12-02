# 🌐 Sistema de Monitoramento Ambiental IoT — Salas 101 e 202

![ESP32](https://img.shields.io/badge/Hardware-ESP32-323232?logo=espressif)
![MQTT](https://img.shields.io/badge/Protocolo-MQTT-660066)
![Node-RED](https://img.shields.io/badge/Backend-Node--RED-8F0000?logo=nodered)
![InfluxDB](https://img.shields.io/badge/Banco-InfluxDB-22ADF6?logo=influxdb)
![Grafana](https://img.shields.io/badge/Dashboard-Grafana-F46800?logo=grafana)
![ODS 3](https://img.shields.io/badge/Agenda%202030-ODS%203-4C9F38)

Projeto acadêmico da disciplina de Internet das Coisas (IoT), desenvolvido no contexto da Universidade Presbiteriana Mackenzie. O sistema apresenta um protótipo de monitoramento ambiental de duas salas de aula, integrando sensores virtuais, comunicação MQTT, processamento de dados, armazenamento histórico, dashboards e alertas automatizados.

**[▶ Apresentação do projeto](https://youtu.be/jRlgJJYUdMA?si=wTcFC5iyEliEPmyD)** · **[📄 Artigo acadêmico](Documents/Artigo_Projeto.pdf)** · **[Sala 101](https://wokwi.com/projects/471993538215699457)** · **[Sala 202](https://wokwi.com/projects/471993598759438337)**

## Índice

- [Introdução e ODS 3](#introdução-e-ods-3)
- [Funcionalidades](#funcionalidades)
- [Arquitetura](#arquitetura)
- [Tecnologias e componentes](#tecnologias-e-componentes)
- [Comunicação MQTT e dados](#comunicação-mqtt-e-dados)
- [Regras de alerta](#regras-de-alerta)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como reproduzir o projeto](#como-reproduzir-o-projeto)
- [Testes e validação](#testes-e-validação)
- [Imagens do projeto](#imagens-do-projeto)
- [Solução de problemas](#solução-de-problemas)
- [Limitações e melhorias futuras](#limitações-e-melhorias-futuras)
- [Referências](#referências)

## Introdução e ODS 3

A qualidade do ambiente interno de uma sala de aula é um fator relevante para o conforto e o bem-estar de estudantes, professores e demais usuários. A ventilação insuficiente e condições inadequadas de temperatura e umidade podem prejudicar a experiência de permanência nesses espaços. Nesse cenário, a Internet das Coisas permite coletar e acompanhar indicadores ambientais continuamente, apoiando a identificação de situações que merecem atenção.

O projeto propõe uma solução educacional de monitoramento das salas 101 e 202 por meio de dois dispositivos ESP32 simulados. Cada dispositivo coleta informações de temperatura, umidade e uma estimativa simulada de CO₂, transmitindo-as a uma infraestrutura que processa as leituras, registra seu histórico e envia comandos de sinalização de acordo com as condições observadas.

### Agenda 2030 — ODS 3: Saúde e Bem-Estar

Os Objetivos de Desenvolvimento Sustentável (ODS) integram a Agenda 2030 das Nações Unidas, composta por 17 objetivos voltados ao desenvolvimento sustentável em suas dimensões social, econômica e ambiental.

A referência adotada neste trabalho é o **ODS 3 — Saúde e Bem-Estar**, especificamente a **meta 3.9**, que busca reduzir, até 2030, a ocorrência de mortes e doenças associadas a substâncias químicas perigosas e à poluição ou contaminação do ar, da água e do solo.

O protótipo relaciona-se à dimensão da qualidade do ar dessa meta por meio do acompanhamento de indicadores ambientais, da identificação de condições potencialmente inadequadas e da comunicação de alertas. O histórico de medições também ilustra como dados podem subsidiar decisões sobre ventilação e conforto em espaços educacionais.

Trata-se de uma demonstração acadêmica de tecnologia aplicada à prevenção e à conscientização ambiental, não de uma comprovação de redução de doenças nem de um instrumento certificado de avaliação da qualidade do ar. Os limites de alerta são parâmetros do protótipo, e não valores oficiais da ONU.

Fonte: [Nações Unidas no Brasil — ODS 3 e meta 3.9](https://brasil.un.org/pt-br/sdgs/03).

## Funcionalidades

- Monitoramento independente das salas 101 e 202.
- Coleta simulada de temperatura (°C), umidade relativa (%) e CO₂ estimado (ppm).
- Publicação de telemetria aproximadamente a cada três segundos.
- Classificação das leituras em três estados: normal, atenção e crítico.
- Sinalização por LED RGB e buzzer nos dispositivos simulados.
- Armazenamento de séries temporais no InfluxDB.
- Visualização das métricas em dashboards do Grafana.
- Envio de mensagens ao Telegram em condições críticas, mediante configuração de um bot.
- Testes independentes do simulador por meio dos nós Inject do Node-RED.

## Arquitetura

```mermaid
flowchart LR
    S1["Sala 101 / ESP32"]
    S2["Sala 202 / ESP32"]
    M["Broker MQTT"]
    N["Node-RED"]
    I[("InfluxDB")]
    G["Grafana"]
    T["Telegram"]
    D["Debug"]
    S1 -->|Telemetria| M
    S2 -->|Telemetria| M
    M -->|Dados JSON| N
    N -->|Estado dos atuadores| M
    M -->|LED e buzzer| S1
    M -->|LED e buzzer| S2
    N -->|HTTP POST / Line Protocol| I
    I -->|Consultas| G
    N -->|Alerta crítico via HTTP| T
    N --> D
```

Os ESP32 publicam dados no broker MQTT. O Node-RED recebe as mensagens, aplica as regras de alerta e distribui as saídas para o banco de dados, a depuração, os atuadores e o Telegram. O Grafana consulta o InfluxDB, não o broker MQTT diretamente.

## Tecnologias e componentes

| Tecnologia | Responsabilidade |
| --- | --- |
| [Wokwi](https://wokwi.com/) | Simulação dos circuitos e sensores |
| ESP32 / Arduino C++ | Leitura de sensores, Wi-Fi, publicação MQTT e atuação |
| MQTT / [HiveMQ](https://www.hivemq.com/mqtt/public-mqtt-broker/) | Comunicação publish/subscribe |
| [Node-RED](https://nodered.org/) | Processamento, regras de alerta e integração HTTP |
| [InfluxDB](https://www.influxdata.com/) | Armazenamento de séries temporais |
| [Grafana](https://grafana.com/) | Dashboards e visualização histórica |
| [Telegram Bot API](https://core.telegram.org/bots/api) | Notificações de condições críticas |

Bibliotecas do firmware: PubSubClient, DHT sensor library for ESPx (DHTesp), ArduinoJson, WiFi e WiFiClient. As três primeiras estão listadas em `libraries.txt`; as duas últimas integram o ambiente Arduino para ESP32.

### Componentes virtuais por sala

| Componente | Conexão no ESP32 | Função |
| --- | --- | --- |
| ESP32 DevKit-C V4 | — | Microcontrolador |
| DHT22 | GPIO 15 | Temperatura e umidade |
| Sensor de gás (MQ135 no código) | GPIO 34 (AOUT) | Entrada analógica para estimativa simulada de CO₂ |
| LED RGB | GPIO 25 (R), 26 (G), 27 (B) | Sinalização visual |
| Buzzer | GPIO 14 | Sinalização sonora |

Os diagramas originais estão nos arquivos `diagram.json`. A montagem é virtual e não constitui projeto elétrico validado para instalação física.

> O firmware converte a leitura analógica de 0 a 4095 para uma faixa de 400 a 3000 ppm por mapeamento linear. Isso é uma aproximação para simulação, não uma medição de CO₂ calibrada.

## Comunicação MQTT e dados

| Parâmetro | Configuração original |
| --- | --- |
| Wi-Fi virtual | Wokwi-GUEST (sem senha) |
| Broker | `broker.hivemq.com` |
| Porta | `1883` |
| TLS | Desativado |
| QoS dos nós MQTT | 0 |
| Intervalo de publicação | Aproximadamente 3 segundos |

| Sala | Publicação | Recepção de comandos |
| --- | --- | --- |
| 101 | `escola/sala101/dados` | `escola/sala101/atuador` |
| 202 | `escola/sala202/dados` | `escola/sala202/atuador` |

Exemplo ilustrativo de mensagem JSON:

```json
{
  "sala": "Sala_101",
  "temperatura": 26.5,
  "umidade": 55,
  "co2": 850
}
```

O Node-RED normaliza a identificação da sala e converte os dados para o Line Protocol do InfluxDB:

```text
qualidade_ar,sala=Sala_101 temperatura=26.5,umidade=55,co2=850
```

- Measurement: `qualidade_ar`
- Tag: `sala` (`Sala_101` ou `Sala_202`)
- Fields: `temperatura`, `umidade`, `co2`

## Regras de alerta

A tabela representa a lógica executável dos dois nós Function. O estado crítico tem precedência sobre os demais.

| Estado MQTT | Condição | LED | Buzzer | Telegram |
| --- | --- | --- | --- | --- |
| `NORMAL` | CO₂ ≤ 1000 ppm e temperatura ≤ 30 °C | Verde | Desligado | Não |
| `ATENCAO` | CO₂ > 1000 ppm ou temperatura > 30 °C, sem condição crítica | Laranja | Desligado | Não |
| `CRITICO` | CO₂ > 2000 ppm ou temperatura ≥ 45 °C | Vermelho | Ligado | Sim |

A umidade é registrada, mas não participa das regras de alerta atuais. O código usa 45 °C como limiar crítico de temperatura, apesar de um comentário mencionar 50 °C. Embora a notificação mencione exaustores, o circuito implementa apenas LED e buzzer. Os parâmetros são didáticos, não recomendações de saúde ou segurança.

## Estrutura do repositório

```text
Monitoramento-IoT-Faculdade/
├── Documents/
│   ├── Artigo_Projeto.pdf
│   └── Video_Apresentacao.mov
├── Grafana/
│   └── Link Grafana.pdf
├── Imagens/
│   ├── grafana
│   ├── node-red
│   ├── telegram
│   └── Wokwi
├── Node-RED/
│   └── node-red.json
├── Wokwi/
│   ├── Psala-101/
│   │   ├── sketch.ino
│   │   ├── diagram.json
│   │   ├── libraries.txt
│   │   └── wokwi-project.txt
│   └── PSala-202 /
│       ├── sketch.ino
│       ├── diagram.json
│       ├── libraries.txt
│       └── wokwi-project.txt
└── README.md
```

A pasta da sala 202 contém um espaço no final do nome original. No Windows, isso pode dificultar o checkout; se necessário, use Linux/WSL com o repositório no sistema de arquivos Linux ou baixe os arquivos separadamente. As imagens estão armazenadas sem extensão.

## Como reproduzir o projeto

O roteiro permite montar uma infraestrutura própria, sem depender das contas, tokens ou dashboards da equipe original. Para validar apenas o processamento básico, basta configurar Node-RED e MQTT; InfluxDB, Grafana e Telegram completam a experiência.

### 1. Pré-requisitos

- Git (ou download dos arquivos pelo GitHub).
- Node.js em versão LTS compatível com a versão escolhida do Node-RED e npm.
- Navegador com acesso ao Wokwi.
- InfluxDB 2.x/Cloud TSM compatível com a API v2 e consultas Flux.
- Grafana local ou Grafana Cloud.
- Conta e bot próprios no Telegram, para testar notificações (opcional).
- Conexão à internet para o broker e serviços em nuvem.

### 2. Obter os arquivos

```bash
git clone https://github.com/Pehzinz/Monitoramento-IoT-Faculdade.git
cd Monitoramento-IoT-Faculdade
```

O arquivo principal do backend é [Node-RED/node-red.json](Node-RED/node-red.json).

> **Segurança — leia antes de importar:** o fluxo original contém credenciais gravadas diretamente no código. Não utilize esses valores. Os responsáveis devem revogá-los e substituí-los, inclusive se já tiverem sido removidos da versão atual, pois podem permanecer no histórico Git. Configure credenciais próprias por variáveis de ambiente. Não publique tokens ou identificadores de chats. Mantenha as saídas HTTP desconectadas até configurar os serviços e realize os ajustes antes do primeiro Deploy.

### 3. Preparar o InfluxDB

1. Crie uma instância compatível com API v2 e Flux (por exemplo, InfluxDB OSS 2.x local).
2. Crie uma organização e um bucket, por exemplo `escola_iot_v2`.
3. Gere um token com permissão de escrita para o Node-RED e outro com permissão de leitura para o Grafana.
4. Anote a URL base, o nome da organização e o bucket. Para uma instalação local padrão, a URL base pode ser `http://localhost:8086`.

Consulte a [documentação do InfluxDB](https://docs.influxdata.com/influxdb/v2/).

### 4. Preparar o Telegram (opcional)

1. Converse com o bot oficial [@BotFather](https://t.me/BotFather).
2. Crie um bot com `/newbot` e guarde o token de forma privada.
3. Abra uma conversa com o novo bot e envie uma mensagem de teste.
4. Consulte o método `getUpdates` da Bot API por um cliente HTTP privado usando seu token e identifique `message.chat.id` da sua própria conversa.
5. Não compartilhe os valores retornados nem o token.

Consulte a [documentação oficial da Bot API](https://core.telegram.org/bots/api#getupdates). Se não utilizar Telegram, mantenha as duas saídas HTTP de notificação desconectadas.

### 5. Instalar e iniciar o Node-RED

Instale o Node.js e confirme a instalação:

```bash
node --version
npm --version
npm install -g node-red
```

Antes de iniciar o processo, configure as variáveis de ambiente com seus próprios valores. Não salve os comandos preenchidos no Git. Se não usar Telegram, omita as variáveis correspondentes.

Linux/macOS:

```bash
export INFLUX_TOKEN='SEU_TOKEN_DE_ESCRITA'
export TELEGRAM_BOT_TOKEN='SEU_TOKEN_DO_BOT'
export TELEGRAM_CHAT_ID='SEU_CHAT_ID'
node-red
```

Windows (PowerShell):

```powershell
$env:INFLUX_TOKEN = 'SEU_TOKEN_DE_ESCRITA'
$env:TELEGRAM_BOT_TOKEN = 'SEU_TOKEN_DO_BOT'
$env:TELEGRAM_CHAT_ID = 'SEU_CHAT_ID'
node-red
```

Abra [http://localhost:1880](http://localhost:1880/) no navegador. Para uso duradouro, prefira um mecanismo seguro de armazenamento de segredos que não os registre no histórico do terminal.

### 6. Importar e configurar os fluxos

1. No editor Node-RED, abra o menu superior direito → **Import** e selecione `Node-RED/node-red.json`.
2. Confirme a importação, mas **ainda não clique em Deploy**.
3. Nos nós **Logica Sala 101** e **Logica Sala 202**, substitua as declarações originais do token e chat por:

   ```javascript
   var botToken = env.get("TELEGRAM_BOT_TOKEN");
   var chatId = env.get("TELEGRAM_CHAT_ID");
   ```

4. Nos mesmos nós, substitua o valor fixo do cabeçalho Authorization de `msgInflux` por:

   ```javascript
   "Authorization": "Token " + env.get("INFLUX_TOKEN"),
   ```

5. Para tornar o Telegram opcional, altere a condição de envio nos dois nós para:

   ```javascript
   if (statusAlerta === "CRITICO" && botToken && chatId) {
   ```

   Mantenha o restante do corpo e as quatro saídas. Se ainda não usar InfluxDB, desconecte sua saída HTTP.

6. Edite o nó HTTP **Enviar ao InfluxDB** e configure o método POST e a URL da sua instância:

   ```text
   http://localhost:8086/api/v2/write?org=SUA_ORG&bucket=escola_iot_v2&precision=s
   ```

   Use o endereço correto para o ambiente em que o Node-RED executa. Em containers separados ou na nuvem, localhost pode apontar para o serviço errado. Codifique caracteres especiais nos parâmetros da URL, quando necessário.

7. Nos nós MQTT de entrada e saída, confira broker, porta e tópicos. Nos nós de entrada, selecione a saída como objeto JSON analisado (*parsed JSON object*), garantindo que os nós Function recebam as propriedades `msg.payload.temperatura`, `msg.payload.umidade` e `msg.payload.co2`.
8. Use um prefixo MQTT exclusivo para sua equipe em todos os quatro tópicos e nos dois firmwares, por exemplo `escola/SEU_IDENTIFICADOR/sala101/dados`. Faça o mesmo para os tópicos de atuadores e da sala 202. O broker público não oferece isolamento.
9. Clique em **Deploy** e abra a aba **Debug**.

O fluxo utiliza nós nativos de MQTT, Function, Inject, HTTP Request e Debug; não exige um pacote adicional específico de InfluxDB ou Telegram.

### 7. Executar os ESP32 no Wokwi

| Sala | Simulação | Código |
| --- | --- | --- |
| 101 | [Abrir no Wokwi](https://wokwi.com/projects/471993538215699457) | [Arquivos](Wokwi/Psala-101/) |
| 202 | [Abrir no Wokwi](https://wokwi.com/projects/471993598759438337) | [Arquivos](Wokwi/PSala-202%20/) |

1. Abra os projetos em abas separadas e crie cópias editáveis, se necessário.
2. Verifique `sketch.ino`, `diagram.json` e `libraries.txt`. Para montar a simulação do zero, crie dois projetos ESP32 Arduino no Wokwi e copie o conteúdo dos respectivos arquivos.
3. Ajuste `mqtt_server`, `mqtt_port`, `topic_pub` e `topic_sub` para corresponder à configuração do Node-RED. Mantenha identificações diferentes para as salas.
4. Clique em **Start Simulation** nos dois projetos.
5. No Serial Monitor, confirme a conexão Wi-Fi, a conexão MQTT e a publicação dos dados.
6. Clique nos sensores virtuais para alterar as condições e observe o retorno dos estados por MQTT.

A configuração original usa um broker público sem criptografia; utilize somente dados fictícios. Para um cenário real, seria necessário adaptar código e infraestrutura para autenticação, TLS e isolamento de tópicos.

### 8. Configurar o Grafana

O arquivo [Link Grafana.pdf](Grafana/Link%20Grafana.pdf) contém a referência ao painel original. Para uma reprodução independente, crie o seu próprio dashboard — o repositório não contém um JSON exportado do painel.

1. Acesse sua instância Grafana.
2. Abra **Connections → Data sources → Add data source → InfluxDB** (os menus podem variar conforme a versão).
3. Escolha **Flux** e informe URL, organização, bucket e token de leitura do InfluxDB.
4. Clique em **Save & test**.
5. Crie um dashboard e adicione um painel de séries temporais.
6. Utilize a consulta de exemplo para visualizar a temperatura da sala 101:

   ```flux
   from(bucket: "escola_iot_v2")
     |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
     |> filter(fn: (r) => r._measurement == "qualidade_ar")
     |> filter(fn: (r) => r.sala == "Sala_101")
     |> filter(fn: (r) => r._field == "temperatura")
   ```

7. Duplique o painel para os campos `umidade` e `co2` e para a tag `Sala_202`. Altere o bucket se tiver escolhido outro nome.
8. Configure unidades (°C, %, ppm), período de consulta e atualização automática, por exemplo a cada cinco segundos, se disponível.

## Testes e validação

Os nós **Simular Sala 101** e **Simular Sala 202** permitem validar a lógica sem depender do Wokwi. Confira primeiro se as saídas externas estão configuradas ou desconectadas. Conecte temporariamente um nó Debug à terceira saída de cada Function para observar o estado retornado, ou acompanhe o LED e buzzer na simulação.

| Caso | Temperatura | CO₂ | Estado esperado |
| --- | ---: | ---: | --- |
| Normal | 25 °C | 800 ppm | NORMAL |
| Atenção por CO₂ | 25 °C | 1500 ppm | ATENCAO |
| Atenção por temperatura | 31 °C | 800 ppm | ATENCAO |
| Crítico por CO₂ | 25 °C | 2359 ppm | CRITICO |
| Crítico por temperatura | 45 °C | 800 ppm | CRITICO |
| Limite de CO₂ | 30 °C | 1000 ppm | NORMAL |
| Limite superior de atenção | 30 °C | 2000 ppm | ATENCAO |

Os exemplos Inject presentes no repositório devem resultar em ATENCAO para a sala 101 (40,5 °C; 1500 ppm) e CRITICO para a sala 202 (24 °C; 2359 ppm).

### Checklist de reprodução

- [ ] Os dois ESP32 conectam-se ao broker e publicam em tópicos distintos.
- [ ] O Node-RED recebe objetos JSON e classifica os estados.
- [ ] LED e buzzer respondem ao estado enviado para cada sala.
- [ ] O nó HTTP do InfluxDB retorna sucesso (normalmente HTTP 204).
- [ ] Os dados aparecem no InfluxDB com a tag e os campos esperados.
- [ ] O Grafana exibe as três métricas das duas salas.
- [ ] O bot próprio recebe uma notificação crítica, se habilitado.

## Imagens do projeto

Capturas originais na pasta [Imagens](Imagens/).

### Simulação Wokwi

![Circuito virtual no Wokwi](Imagens/Wokwi)

### Fluxos Node-RED

![Fluxo Node-RED](Imagens/node-red)

### Dashboard Grafana

![Dashboard Grafana](Imagens/grafana)

### Notificações Telegram

![Notificação Telegram](Imagens/telegram)

Caso as imagens não sejam renderizadas pelo GitHub por não possuírem extensão, abra os arquivos diretamente na pasta Imagens.

## Solução de problemas

| Problema | Verificação sugerida |
| --- | --- |
| ESP32 não conecta | Confira Wi-Fi Wokwi-GUEST, broker, porta e disponibilidade |
| Node-RED não recebe mensagens | Verifique conexão MQTT, tópicos e Deploy |
| Leituras chegam como zero | Confirme o formato JSON; o firmware também substitui leituras inválidas do DHT22 por zero |
| LED ou buzzer não responde | Confira o tópico e os estados NORMAL, ATENCAO ou CRITICO |
| InfluxDB retorna 401/403 | Verifique token e permissões |
| InfluxDB retorna 400/404 | Confira Line Protocol, URL, organização e bucket |
| Grafana não mostra dados | Confira token, bucket, measurement, tags, fields e período |
| Telegram não envia | Confira token, chat ID, conversa iniciada com o bot e condição crítica |
| Mensagens de outras equipes aparecem | Use prefixo MQTT exclusivo e, para maior proteção, broker autenticado |

## Limitações e melhorias futuras

- A concentração de CO₂ é simulada por mapeamento linear, sem calibração.
- Os limiares são acadêmicos; uma aplicação real exigiria critérios técnicos validados.
- O broker original é público e não criptografado.
- O fluxo envia um alerta Telegram a cada leitura crítica; pode-se limitar a frequência e notificar mudanças de estado.
- O tratamento de leituras inválidas pode ser aprimorado para não interpretar falhas como condições normais.
- Uma versão futura poderia exportar o dashboard Grafana em JSON e disponibilizar Docker Compose com configuração segura de segredos.
- A integração com sistemas reais de ventilação exigiria projeto específico e validação técnica; não foi implementada nesta versão.

## Referências

- [ONU Brasil — Objetivo de Desenvolvimento Sustentável 3](https://brasil.un.org/pt-br/sdgs/03)
- [Documentação Wokwi](https://docs.wokwi.com/)
- [Instalação local do Node-RED](https://nodered.org/docs/getting-started/local)
- [Node-RED — variáveis de ambiente](https://nodered.org/docs/user-guide/environment-variables)
- [InfluxDB v2](https://docs.influxdata.com/influxdb/v2/)
- [Grafana — fonte de dados InfluxDB](https://grafana.com/docs/grafana/latest/datasources/influxdb/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Artigo acadêmico do projeto](Documents/Artigo_Projeto.pdf)

---

Projeto desenvolvido para fins acadêmicos e educacionais, demonstrando a aplicação de IoT no monitoramento ambiental e sua relação com os Objetivos de Desenvolvimento Sustentável.
