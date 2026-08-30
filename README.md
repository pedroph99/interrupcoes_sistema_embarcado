# Projeto 2 - Controle de Cadência de LED via EXTI

**Objetivo:** Desenvolver um sistema utilizando a placa NUCLEO-L476RG e o periférico EXTI (External Interrupt) para que um LED pisque com uma frequência variável controlada pelo botão de usuário (botão azul).

## Hardware e Software Utilizados
* **Placa:** NUCLEO-L476RG
* **Saída Digital (LED):** PA5 (LED Verde)
* **Entrada Digital (Botão):** PC13 (Botão Azul / BLUE_BUTTON)
* **Ambiente de Desenvolvimento:** STM32CubeIDE
* **Bibliotecas:** HAL (Hardware Abstraction Layer)

## Como Funciona a Lógica do Código
O projeto une o conceito de PWM gerado por software com o uso de interrupções de hardware (EXTI).

1. **Estado Inicial:** O sistema declara uma variável global de frequência inicializada em 1. O loop principal executa a função de PWM contínuo, fazendo o LED piscar a 1 Hz.
2. **Geração da Interrupção:** Ao pressionar o botão azul, o hardware detecta a mudança de estado no pino PC13 e gera uma interrupção EXTI, paralisando temporariamente o fluxo do programa.
3. **Tratamento (Callback):** A biblioteca HAL aciona automaticamente a função `HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)`. Dentro dela, o código verifica se a interrupção veio do botão.
4. **Uso de Ponteiros:** Através de um ponteiro (`pointer_current_frequency`), o código altera o valor da variável de frequência de forma segura na memória, alternando seu valor de 1 para 2 (ou de 2 para 1).
5. **Retomada:** A interrupção é finalizada e o loop principal retoma a execução do PWM, agora utilizando a nova frequência ajustada.

## Como Executar
1. Clone este repositório e abra o projeto no **STM32CubeIDE**.
2. Compile o código clicando no ícone de "Build" (martelo).
3. Grave o firmware na placa através do ST-LINK usando o botão "Run".

## Resultados Esperados
* O sistema começará com o LED piscando a uma cadência de 1 Hz (uma vez por segundo).
* A cada vez que o botão azul for pressionado, a interrupção alterará a cadência do LED para 2 Hz (duas piscadas por segundo), alternando indefinidamente entre esses dois estados a cada novo clique.
