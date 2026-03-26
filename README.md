# Monitor Ambiental Inteligente com Log em EEPROM

## Descrição

Este projeto implementa um sistema de **monitoramento ambiental interativo** utilizando a plataforma Arduino. O dispositivo é capaz de medir temperatura, umidade e luminosidade em tempo real, exibindo os dados de forma dinâmica em um display LCD I2C.

O diferencial deste projeto é a sua **interface de configuração via Joystick**, que permite ao usuário definir limites de alerta personalizados diretamente no hardware, sem a necessidade de reprogramação. Além disso, o sistema utiliza a memória **EEPROM** para persistência de dados e um módulo **RTC** para o registro histórico (Data Logging) preciso de cada leitura.

\---

## Componentes Utilizados

* **Arduino Uno** (ou compatível)
* **Sensor DHT11** (Temperatura e Umidade)
* **LDR** (Sensor de Luminosidade)
* **Display LCD 16x2 com Módulo I2C**
* **Módulo RTC DS1307** (Realógio de Tempo Real)
* **Joystick Analógico** (Eixos X, Y e Botão Select)
* **LEDs** (1x Verde, 1x Vermelho)
* **Buzzer Ativo**
* **Resistores e Protoboard**
* **Jumpers**

\---

## Mapeamento de Pinos

### Sensores e Atuadores

|Função|Dispositivo|Pino|
|-|-|-|
|Leitura de Temp/Umid|**DHT11**|D2|
|Leitura de Luminosidade|**LDR**|A0|
|Indicador de Sistema OK|**LED Verde**|D8|
|Indicador de Alerta|**LED Vermelho**|D7|
|Alerta Sonoro|**Buzzer**|D9|

### Interface e Comunicação

|Função|Dispositivo|Pino|
|-|-|-|
|Navegação (Eixo Y)|**Joystick Y**|A2|
|Seleção/Troca de Menu|**Joystick SW**|D3|
|Comunicação I2C|**SDA / SCL**|A4 / A5|

\---

## Funcionamento do Sistema

### 1\. Inicialização e Intro

Ao iniciar, o sistema executa uma sequência de boas-vindas com animações customizadas no LCD (caracteres especiais) e bips sincronizados no buzzer. Durante o setup, o Arduino recupera da **EEPROM** as últimas configurações de limites e a unidade de medida ($^\\circ C$ ou $^\\circ F$) salvas pelo usuário.

### 2\. Monitoramento em Tempo Real

No estado principal (Menu 0), o display alterna automaticamente a cada 3 segundos entre três telas:

* **Informações de Tempo:** Exibe Data e Hora atual via RTC.
* **Clima:** Exibe Temperatura e Umidade, comparando com os limites configurados.
* **Luminosidade:** Exibe o percentual de luz e o status geral de segurança.

### 3\. Gestão de Alertas

O sistema valida constantemente se as leituras estão dentro da faixa segura (entre os valores `mínimo` e `máximo` configurados):

* **Status OK:** O LED Verde permanece aceso.
* **Status de Alerta:** Caso qualquer sensor detecte uma anomalia, o LED Vermelho é acionado e o Buzzer emite alertas sonoros intermitentes.

### 4\. Interface de Configuração (Menu)

Ao pressionar o botão do Joystick, o usuário navega por 7 telas de ajuste:

1. **Limites de Temperatura** (Mín/Máx)
2. **Limites de Umidade** (Mín/Máx)
3. **Limites de Luminosidade** (Mín/Máx)
4. **Unidade de Medida** ($^\\circ C$ ou $^\\circ F$)

Os ajustes são feitos movendo o Joystick para cima ou para baixo. Cada alteração é salva automaticamente na EEPROM.

### 5\. Data Logging (Registro de Dados)

A cada minuto, o sistema registra o estado atual do ambiente:

* **Serial:** Envia os dados formatados para o Monitor Serial (9600 baud).
* **EEPROM:** Grava o Timestamp e os valores dos sensores em um log circular de 60 posições.

\---

## Estrutura do Código

* **`setup()`**: Configura pinos, inicializa bibliotecas (Wire, LCD, RTC, DHT) e carrega preferências da EEPROM.
* **`loop()`**: Ciclo principal que lê sensores, gerencia alertas e controla a máquina de estados do menu.
* **`navegacaoMenu()`**: Gerencia a lógica de troca de telas e debounce do botão do joystick.
* **`configurarDispositivo()`**: Lógica aritmética para ajuste dos parâmetros de monitoramento.
* **`gestaoAlertas()`**: Controla as saídas físicas (LEDs/Buzzer) baseando-se na lógica booleana dos sensores.
* **`logSerial()` \& `salvarLog()`**: Funções responsáveis pelo histórico e armazenamento de dados.

\---

## Objetivos do Projeto

Este projeto visa aplicar conceitos avançados de sistemas embarcados, tais como:

* Protocolos de comunicação serial (**I2C**).
* Manipulação de memória não-volátil (**EEPROM**).
* Sincronização de eventos com **RTC** e **Millis()**.
* Lógica de controle e interfaces homem-máquina (HMI).

