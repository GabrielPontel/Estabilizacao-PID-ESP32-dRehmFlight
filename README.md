# Estabilização de uma viga com dois motores brushless (ESP32 + PID)

**Status:** projeto concluído em dezembro de 2026 e apresentado no 17º CONICT do IFSP.

Este é o repositório da minha Iniciação Científica no IFSP, câmpus Presidente Epitácio. O título da proposta é *Desenvolvimento de uma Aplicação Web do Controlador PID para Estabilização de um Motor Brushless via ESP32*. O repositório se chamava Projeto-IC e foi renomeado.

A bancada é uma viga apoiada no centro, com um motor brushless em cada ponta. Um ESP32 lê a inclinação por um sensor inercial e corrige o empuxo dos dois motores com um PID em cascata. O firmware é uma adaptação do [dRehmFlight](https://github.com/nickrehm/dRehmFlight), um controlador de voo open-source.

![Viga estabilizando com o BMI323 por SPI](midia/estabilizacao.gif)

*BMI323 por SPI, acelerador em 1150 µs e o PID final. [Vídeo em melhor qualidade](midia/estabilizacao.mp4).*

Depois da sintonia por Ziegler-Nichols e de uma rodada de refinamento em teste, fiquei com **Kp 0,31, Ki 0,4 e Kd 0,14**.

## Por onde começar

Se o objetivo é só ver a viga estabilizando, vá direto para [`codigos_estabilizacao_dRehmFlight/`](codigos_estabilizacao_dRehmFlight). Lá há quatro versões já com o PID final, uma para cada forma de ligar o sensor: MPU6050 por I2C, BMI323 por I2C, BMI323 por SPI e BMI323 usando o filtro interno.

Se você está montando a bancada do zero, comece por [`testes_componentes/`](testes_componentes). Cada teste valida uma peça isolada (MPU6050, BMI323 por SPI e por I2C, o microcontrolador do GY-601N1 e os ESCs com os motores) antes de juntar tudo. Assim, quando algo não funcionar no firmware completo, já se sabe que fiação e protocolo estão certos.

As outras pastas contam como cheguei aos resultados:

- [`buscar_PID/`](buscar_PID) descreve a busca dos ganhos e guarda os CSVs de todos os ensaios.
- [`comparativos/`](comparativos) tem o script, os dados e os gráficos da comparação entre sensores.
- [`proposta/`](proposta) tem o PDF da proposta enviada pelo SUAP.

## O que a comparação entre sensores mostrou

Rodei cada configuração com o mesmo PID e o mesmo acelerador (1150 µs): 1 minuto parado e 3 minutos com os motores armados.

| | MPU6050 I2C | BMI323 I2C | BMI323 SPI | BMI323 SPI + filtro |
|---|---|---|---|---|
| Desvio padrão do roll (°) | 0,194 | 0,186 | 0,156 | 0,185 |
| Período médio do laço (µs, alvo 500) | 1165 | 1181 | 792 | 785 |
| Estouros por segundo (≥ 4000 µs) | 86 | 85 | 0 | 0 |
| Trepidação com motores (mg, 2–40 Hz) | 42,9 | 75,4 | 89,3 | não registrada |

O que mais pesou foi o barramento, não o sensor. Por I2C, os dois sensores deixaram o laço com mais que o dobro do período desejado e com dezenas de estouros por segundo. Passando o BMI323 para SPI, o período caiu para perto de 790 µs e os estouros zeraram. Por outro lado, o MPU6050 foi o que menos captou a vibração dos motores.

![Jitter do tempo do laço](comparativos/resultados/graficos/3_jitter_tempo_colunas.png)

Foi uma corrida por configuração, então os números servem para comparar entre si e não como medida definitiva. Definições e os demais gráficos estão no [README de `comparativos/`](comparativos/README.md).


## Licença

Distribuído sob a licença MIT, a mesma do [dRehmFlight](https://github.com/nickrehm/dRehmFlight). Veja o arquivo [`LICENSE`](LICENSE).
