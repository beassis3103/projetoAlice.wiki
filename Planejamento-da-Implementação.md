# Planejamento da Implementação no Alice

### Objetos utilizados

A animação é composta pelos seguintes objetos, cada um instanciado a partir de uma classe do Alice:

* Câmera: responsável pelo enquadramento e visão da cena
* Cenário de fundo do mar: ambiente onde a animação acontece
* Peixito1 e Peixito2: dois peixes-palhaço, instâncias da mesma classe
* Peixita: peixe azul
* Tutu: tubarão

### Métodos utilizados

Para animar os objetos, foram utilizados os seguintes métodos, herdados da classe base dos personagens:

* say(): usado para os personagens falarem com balões de texto
* move(forward / backward): movimenta os personagens para frente e para trás na cena
* turn(left / right): realiza a rotação dos personagens, permitindo mudar de direção
* delay(): controla o tempo de espera entre uma ação e outra

