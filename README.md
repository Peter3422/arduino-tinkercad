# Arduino no Tinkercad — estudos de 2024

Circuitos e programas Arduino que desenvolvi no Tinkercad em 2024, durante a formação técnica. São estudos de eletrônica e programação embarcada: leitura de sensores, displays, botões, LEDs e buzzer.

> Os projetos originais estão na minha conta do Tinkercad com links privados. Este repositório documenta o que foi construído; código de terceiros usado como referência em algum estudo não é publicado aqui como meu.

## Projetos principais

### Genius / Simon
Jogo da memória completo: 4 botões, 4 LEDs e buzzer. A sequência é gerada com `random()`, cada cor tem seu tom com `tone()`, e o jogador repete a sequência até errar.
**Componentes:** Arduino Uno · 4 botões · 4 LEDs · buzzer · resistores

### Piano eletrônico — "Som e butao"
Piano com 7 botões, cada um tocando uma nota da escala no buzzer.
**Componentes:** Arduino Uno · 7 botões · buzzer · resistores

### Semáforo duplo — "Spectacular Leelo"
Semáforo de cruzamento com dois Arduinos, um para cada via, sincronizando os tempos de verde, amarelo e vermelho.
**Componentes:** 2× Arduino Uno · LEDs vermelho/amarelo/verde · resistores

### Fotoresistor com LCD (lux)
Leitura de luminosidade com LDR, conversão para lux e exibição em display LCD.
**Componentes:** Arduino Uno · LDR (fotoresistor) · LCD 16×2 · resistores

### Luminosidade no serial — "lum"
Leitura do LDR enviada ao monitor serial, estudo de entrada analógica e mapeamento de valores.
**Componentes:** Arduino Uno · LDR · resistor

### Sensor de temperatura com LCD — "barretosensor"
Medição de temperatura exibida em display LCD.
**Componentes:** Arduino Uno · sensor de temperatura · LCD 16×2

### Relógio em display de 7 segmentos (I2C)
Relógio exibido em display de 7 segmentos com comunicação I2C.
**Componentes:** Arduino Uno · display 7 segmentos I2C

### Protótipo "Just Dance" (LCD)
Protótipo de jogo de ritmo com display LCD — ficou como experimento, com erros conhecidos não resolvidos na época.
**Componentes:** Arduino Uno · LCD 16×2 · botões

### DHT11
Estudos de temperatura e umidade com sensor DHT11 (algumas cópias/variações do mesmo circuito).
**Componentes:** Arduino Uno · DHT11

## Resumo

- 16 circuitos na conta, cerca de 10 projetos únicos (o restante são cópias e variações).
- Temas: entradas digitais e analógicas, PWM e `tone()`, displays LCD e 7 segmentos, I2C, sensores de luz, temperatura e umidade, lógica de jogos.

## Links

Os circuitos estão no Tinkercad com visibilidade privada. Links públicos podem ser adicionados aqui quando os projetos forem tornados públicos na plataforma.
