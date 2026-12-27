# Cálculo de Cabos

- Endereço: https://ricardocoelho1977-bot.github.io/cabos/
- Escolhe a secção de cabos elétricos (Ib, In, Iz, I2 e queda de tensão). Valores dos cabos da folha «Calculo Cabos Final Ricardo.xlsx» (quedas a cos φ 0,8); regras das RTIEBT (433.2, 523.6, 525 e quadro 52O) e Iz por modo de instalação (quadros 52-C, 52-D e 52-E; IEC 60364-5-52 em tubo acima de 120 mm² e no agrupamento de cabos enterrados).
- Sistemas: trifásico 400 V, monofásico 230 V, 24 V CA, 24 V CC e 12 V CC. Os condutores por fase são escolhidos em Auto (de 1 a 4, o menor número que cumpre) ou à mão. Em CC a queda usa só a resistência (IEC 60228, ida e volta, condutor a 90 °C ou 70 °C nos fios); em CA usa a da folha.
- As tabelas de cabos são só de consulta; os últimos dados escritos ficam no aparelho (localStorage). Não sincroniza com o Google Drive.
- `sw.js` guarda a app no aparelho para abrir sem rede.
- Tem o mesmo aspeto da Kairos e do Stylos, que estão no repositório `kairos`.
