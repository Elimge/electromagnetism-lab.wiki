_Ver esta página em [English](Theoretical-Foundation-(EN))_

---

Esta seção descreve as leis físicas fundamentais que a simulação utiliza para calcular campos magnéticos.

## Lei de Biot–Savart

A Lei de Biot–Savart é uma equação fundamental da magnetostática que descreve o campo magnético gerado por uma corrente elétrica constante. Ela é o equivalente magnético da Lei de Coulomb para campos elétricos.

A lei afirma que o campo magnético infinitesimal `dB` em um ponto `P`, gerado por um pequeno segmento de condutor `dl` percorrido por uma corrente `I`, é dado por:

<div align="center">
  <img src="https://latex.codecogs.com/svg.image?d\mathbf{B}&space;=&space;\frac{\mu_0}{4\pi}&space;\frac{I(d\mathbf{l}&space;\times&space;\mathbf{\hat{r}})}{r^2}" title="d\mathbf{B} = \frac{\mu_0}{4\pi} \frac{I(d\mathbf{l} \times \mathbf{\hat{r}})}{r^2}" />
</div>

Onde:
* `μ₀` é a permeabilidade do vácuo, uma constante fundamental.
* `I` é a corrente no condutor.
* `dl` é um vetor que representa um pequeno trecho do condutor, apontando no sentido da corrente.
* `r̂` é o vetor unitário que aponta do segmento `dl` para o ponto `P` onde o campo está sendo medido.
* `r` é a distância entre o segmento `dl` e o ponto `P`.

Para obter o campo magnético total (**B**) no ponto `P`, é necessário somar (integrar) as contribuições de todos os segmentos de corrente ao longo de todo o condutor. As funções no arquivo `src/lib/physics/biotSavart.ts` são o resultado de resolver essa integral para as geometrias específicas (fio, espira).

---

## Lei de Ampère

A Lei de Ampère é outra lei fundamental que relaciona a circulação do campo magnético ao redor de um caminho fechado com a corrente elétrica líquida que atravessa a área delimitada por esse caminho.

Matematicamente, a lei é expressa como:

<div align="center">
  <img src="https://latex.codecogs.com/svg.image?\oint&space;\mathbf{B}&space;\cdot&space;d\mathbf{l}&space;=&space;\mu_0&space;I_{\text{enc}}" title="\oint \mathbf{B} \cdot d\mathbf{l} = \mu_0 I_{\text{enc}}" />
</div>

Onde:
* `∮ B ⋅ dl` é a integral de linha do campo magnético ao longo de um caminho fechado (conhecido como “caminho amperiano”).
* `I_enc` é a corrente elétrica total atravessando a área delimitada pelo caminho.

Embora a Lei de Biot–Savart seja sempre válida, a Lei de Ampère é particularmente útil em situações com alta simetria, como um **fio reto infinito** ou o interior de um **solenoide ideal**, pois simplifica muito os cálculos.