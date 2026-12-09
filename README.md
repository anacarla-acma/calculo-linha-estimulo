# Linhas de Estímulo de Redução de Velocidade | Road Marking Calculator

**Python · Matemática aplicada · Engenharia de tráfego**

[Português](#português) | [English](#english) | [Calculadora interativa / Live demo](https://anacarla-acma.github.io/lrv/)

![Exemplo calculado de distribuição longitudinal de LRV](assets/lrv-exemplo.svg)

## Português

Projeto individual de cálculo da distribuição geométrica de linhas de estímulo de redução de velocidade (LRV). A ferramenta recebe as velocidades inicial e final desejada e calcula a quantidade de linhas, a largura adotada e as posições acumuladas.

### Modelo implementado

As velocidades são convertidas de km/h para m/s. O script utiliza:

$$n=\operatorname{round}\left(\frac{v_i-v_f}{1,47}\right)$$

$$E_i=i\left(v_i-\frac{1,47i}{2}\right),\quad i=1,\ldots,n.$$

O intervalo entre posições consecutivas é dado por $E_i-E_{i-1}$, com $E_0=0$. A extensão informada pelo código inclui a posição da última linha acrescida de sua largura. O código adota larguras de 0,20 m, 0,30 m ou 0,40 m conforme a velocidade inicial.

### Exemplo calculado

Para 60 km/h de velocidade inicial e 30 km/h de velocidade final, o modelo gera seis linhas, com largura de 0,30 m e extensão total de 73,84 m.

### Como executar

Não requer bibliotecas externas.

```bash
python lrv.py
```

A [calculadora web](https://anacarla-acma.github.io/lrv/) reproduz o modelo em JavaScript, acrescentando validação de entradas, representação longitudinal proporcional, gráfico de intervalos, tabela e exportação CSV.

### Limitações

O script original não valida todos os casos de entrada (por exemplo, quantidade de linhas igual a zero). A versão web rejeita entradas inválidas e possíveis sobreposições. As regras aqui descritas são as implementadas no código, não uma verificação independente de conformidade normativa. A ferramenta é demonstrativa e não substitui os manuais vigentes, avaliação local e revisão técnica.

## English

An individual Python project calculating the geometric distribution of transverse speed reduction markings from initial and desired final speeds. The model returns the number of markings, their width, cumulative positions and consecutive intervals.

The complementary [browser calculator](https://anacarla-acma.github.io/lrv/) provides input validation, a proportional longitudinal illustration, an interval plot, a results table and CSV export. No external Python dependencies are required for the original script.

For the 60 to 30 km/h example, the implemented model calculates six markings, each 0.30 m wide, with a total length of 73.84 m. This is a portfolio demonstration, not a certified road design tool or an independent regulatory compliance assessment.

## Autoria / Author

[Ana Carla Machado Alves](https://github.com/anacarla-acma)

O código Python original foi preservado. A calculadora web é um complemento independente, sem distribuição das rotinas CAD proprietárias da Sinalização V6.
