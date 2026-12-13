# Ciclo 01 — Confundimento e Paradoxo de Simpson

> Projeto 1 de 12 do plano "um projeto a cada 15 dias" (2027).
> Janela do ciclo: 30/11/2026 a 14/12/2026.
> Apenas dados simulados ou públicos. Nenhum dado de paciente.

**[Abrir o app interativo](https://davimatfacil.github.io/ciclo-01-confundimento/)**: veja o paradoxo de Simpson aparecer ao mexer na força do confundimento.

## 1. Pergunta do projeto

Por que uma associação pode **inverter de sinal** quando estratificamos por uma terceira variável, e como decidir qual resultado (agregado ou estratificado) responde à pergunta causal?

## 2. Conceitos

- **Confundidor**: variável que influencia a exposição *e* o desfecho, sem ser consequência da exposição.
- **Paradoxo de Simpson**: a associação no total tem sinal oposto ao da associação dentro de cada estrato.
- **Relação entre os dois**: o confundimento é a explicação causal mais comum para a inversão. Mas nem toda inversão se resolve estratificando (ver seção 5).

## 3. Exemplo feito à mão

Dados clássicos de tratamento de cálculos renais (Charig et al., 1986; dados públicos e agregados, usados em muitos livros didáticos).
Desfecho: sucesso do tratamento.

| Pedra | Tratamento A | Tratamento B |
|---|---|---|
| Pequena | 81/87 = 93,1% | 234/270 = 86,7% |
| Grande | 192/263 = 73,0% | 55/80 = 68,8% |
| **Total** | 273/350 = **78,0%** | 289/350 = **82,6%** |

**Leitura:** A é melhor em cada tipo de pedra, mas B parece melhor no total.

**Por que inverte?** A foi aplicado mais em casos difíceis: 263/350 = 75% dos pacientes de A tinham pedra grande, contra 80/350 = 23% em B. O total mistura "qualidade do tratamento" com "dificuldade do caso".

**Padronização (ajuste por estratificação):** aplicar as mesmas proporções de pedra (357 pequenas e 343 grandes em 700) aos dois tratamentos.

- A ajustado = (357 × 0,931 + 343 × 0,730) / 700 ≈ **83,3%**
- B ajustado = (357 × 0,867 + 343 × 0,688) / 700 ≈ **77,9%**

Depois do ajuste, a ordem do total se inverte e fica coerente com os estratos.

**Conferido no Colab (R):** a taxa bruta dá A = 78,0% e B = 82,6% (diferença de −4,6 p.p., B parece melhor). Padronizando pela mesma mistura de pedras (51% pequenas, 49% grandes), A = 83,3% e B = 77,9% (diferença de +5,4 p.p., A é melhor). O sinal da diferença inverte: é o paradoxo de Simpson.

![Padronização](figuras/padronizacao_manual.PNG)

## 4. DAG

```
Gravidade da pedra ──► Tratamento
        │                   │
        └────────► Sucesso ◄┘
```

Gravidade é causa comum de Tratamento e Sucesso, então é confundidor. Ajustar por ela **fecha o caminho de confundimento** (backdoor).

![DAG](figuras/dag.png)

## 5. Quando NÃO estratificar

Se a terceira variável for **consequência** do tratamento (mediador) ou **efeito comum** de tratamento e desfecho (colisor), estratificar piora a estimativa. O mesmo padrão numérico pode pedir a análise agregada ou a estratificada: só o DAG diz qual.

> TODO: escrever 1 parágrafo com um exemplo de colisor e um de mediador.

## 6. Simulação em R

Notebook: [`R/01_simulacao.ipynb`](R/01_simulacao.ipynb) (semente `2027`, n = 20.000).

Passos, sempre gerando a causa antes do efeito (mesma ordem do DAG):

1. **Gravidade** (confundidor): 50% de casos graves.
2. **Tratamento**, dependente da gravidade: `logit P(A) = -1,1 + 2,2·grave` → P(A) = 0,25 nos leves e 0,75 nos graves.
3. **Sucesso**, dependente de tratamento e gravidade: `logit P(sucesso) = 1,9 + 0,5·A − 1,5·grave`.
   - Efeito **verdadeiro** de A: OR = e^0,5 ≈ **1,65** (conhecido de antemão).
4. Comparar `glm(sucesso ~ trat_A)` (bruto) com `glm(sucesso ~ trat_A + grave)` (ajustado).

**Checagem de vazamento / argumento circular:** `grave` é medida antes do tratamento e `sucesso` é gerado por último, sem alimentar nenhuma outra variável. Logo, ajustar por `grave` é legítimo.

## 7. Resultados

![Paradoxo de Simpson](figuras/grafico_simpson.png)

**Taxa de sucesso**

| | Tratamento A | Tratamento B | Quem vence |
|---|---|---|---|
| Leve | 0,925 | 0,878 | A |
| Grave | 0,708 | 0,596 | A |
| **Total** | **0,763** | **0,808** | **B** |

A vence nos dois estratos e perde no total: paradoxo de Simpson.

**Origem do confundimento:** 74,3% dos pacientes de A eram graves, contra 24,8% dos de B.

**Odds ratio de A vs B**

| Estimativa | OR |
|---|---|
| Bruto | 0,77 |
| Ajustado por gravidade | 1,66 |
| Verdadeiro (simulação) | 1,65 |

**Padronização** (peso de graves = 0,495): A = 0,817 e B = 0,738.

**Leitura:** o modelo bruto sugere que A é pior (OR < 1). Ajustando pela gravidade, o modelo recupera o efeito verdadeiro com erro de 0,01.

**Nota:** o OR é *não-colapsável*: mesmo sem confundimento, o OR bruto e o ajustado podem diferir. Aqui a maior parte da diferença (0,77 vs 1,66) vem do confundimento.

## 8. App interativo

**[Abrir o app](https://davimatfacil.github.io/ciclo-01-confundimento/)**: mexa na força do confundimento e veja o paradoxo de Simpson aparecer. Com o controle em 0 (sem confundimento) o paradoxo some. Ele aparece a partir de cerca de 1,4 e fica mais forte conforme o valor sobe.

Roda direto no navegador, com dados 100% simulados (semente 2027, n = 20.000). Código em `docs/index.html`.

## 9. Retrospectiva

- O que funcionou:
- O que foi difícil:
- O que eu faria diferente:
- Ligação com o próximo ciclo (vazamento de dados de propósito):

## 10. Estrutura do repositório

```
ciclo-01-confundimento/
├── README.md
├── R/
│   ├── 01_simulacao.ipynb
│   └── 02_padronizacao.ipynb
├── dados/        # só dados simulados
├── docs/         # o app em HTML (GitHub Pages)
│   └── index.html
└── figuras/
```

## Referências

- Pearl, J. *Causality* (2009) e *The Book of Why* (2018).
- Charig et al. (1986), *BMJ*.
- Hernán & Robins, *Causal Inference: What If*.

