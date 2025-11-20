_Ver esta página em [English](User-Guide-for-Students-(EN))_

---

Este guia irá ensiná-lo a navegar e utilizar todas as funcionalidades do Laboratório Virtual de Eletromagnetismo.

## A Interface

A aplicação está organizada em três áreas principais:

1. **Cabeçalho (Header)**: Localizado no topo da página. Aqui você encontra o título da aplicação, os botões para mudar o idioma (`ES`, `EN`, `PT`), alternar entre os modos claro/escuro e navegar entre as páginas `Simulação`, `Teoria` e `Sobre`.
2. **Painel de Controles**: Situado no canto superior esquerdo (na versão desktop). Reúne todos os controles interativos para modificar o cenário da simulação.
3. **Visualizador 3D**: Ocupa a maior parte da tela. É o espaço onde os modelos 3D são exibidos e onde você pode observar como o campo magnético se comporta.

## Controles Básicos

* **Mover a Câmera**:
  * **Rotacionar**: Clique com o **botão esquerdo** e arraste.
  * **Zoom**: Use a **roda do mouse**.
  * **Mover (Pan)**: Clique com o **botão direito** e arraste.
* **Alterar Tema**: Clique no ícone ☀️/🌙 no cabeçalho.
* **Alterar Idioma**: Escolha `ES`, `EN` ou `PT` no cabeçalho.

---

## A Simulação: Entendendo o que Você Está Vendo

Esta é a parte central da aplicação — aqui a física acontece em tempo real.

### 1. Seleção de Cenários

No Painel de Controles, você pode escolher entre três cenários fundamentais:

* **Fio Reto**: Representa um condutor infinitamente longo percorrido por uma corrente.
* **Espira Circular**: Uma única volta circular de fio.
* **Solenoide**: Uma bobina formada por várias espiras.

Cada cenário apresenta um comportamento característico do campo magnético, permitindo comparar diferentes geometrias.

### 2. Controle de Corrente

* O slider **“Corrente”** ajusta a intensidade da corrente elétrica (em Amperes, A).
* Você pode usar **valores positivos** (corrente no sentido +Y) ou **negativos** (sentido -Y).
* Alternar o sinal da corrente **inverte a direção do campo magnético**, conforme a regra da mão direita.

### 3. O que Significam os Elementos no Visualizador 3D?

#### A Esfera Branca (Ponto de Medição)

A esfera indica o ponto no espaço **P(x, y, z)** onde o campo magnético é calculado em tempo real.

**Interação**:  
Você pode clicar e arrastar a esfera para mudar sua posição:

* No cenário de **Fio Reto**, ela se move livremente no plano horizontal (XZ).
* Na **Espira Circular** e no **Solenoide**, ela se desloca ao longo do eixo vertical (Y), para analisar o campo ao longo da linha de simetria.

Mover essa esfera é a principal forma de explorar como o campo muda de ponto para ponto.

#### A Seta Vermelha (Vetor Campo Magnético)

A seta representa o vetor do campo magnético **B** no ponto onde está a esfera.

* **Direção**: Segue a regra da mão direita, indicando o sentido das linhas de campo.
* **Magnitude**: O comprimento da seta é **proporcional** à intensidade do campo.
  * Campo forte → seta mais longa  
  * Campo fraco → seta mais curta  
  * Sem corrente ou em regiões muito afastadas → seta desaparece

A combinação entre mover a esfera e observar a seta é o que permite construir uma intuição visual sobre o comportamento do campo magnético em diferentes situações.