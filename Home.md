
## O Projeto
<br/>O projeto consiste em um simulador para jogos de corrida com forcefeedback no qual é possível passar todas as sensações de se dirigir um carro a partir de um motor de passo, um encoder incremental para realização de um sistema de loop fechado. Fora isso foi implementado uma funcionalidade na qual por meio de um dispositivo móvel conectado à internet é possível realizar configurações simples por meio de um dashboard (Adafruit) editável conforme suas necessidades.

### Utilização
<br/>Nesta seção descreverei como reproduzir este projeto, e para isso são necessários os seguintes 
### componentes:
<br/>Arduino Leonardo R3
<br/>Motor de Passo Nema 34
<br/>Encoder Incremental
<br/>Driver Dm556 – 5,6 A
<br/>Fonte chaveada estabilizada 24v 10ª 240w
<br/>Resistor 1K 5% (1/4W)
<br/>Módulo Wi-fi Esp8266 Esp-01
<br/>Protoboard Breadboard
<br/>Interruptor ON/OF
<br/>Volante automotivo

### A seguir está o esquema de montagem:
![Esquema de Ligação](https://github.com/GiovanniRS/Volante-com-Force-Feedback/blob/main/esquemaligacao.png?raw=true)
<br/>Para a implementação do MQTT será utilizado o Broker Adafruit, basta criar uma conta e configurar suas variáveis e botões conforme preferir.

### Biblioteca:
<br/>https://www.arduino.cc/en/Reference/softwareSerial
<br/>https://github.com/MartinBloedorn/libFilter
<br/>https://github.com/esp8266/Arduino
