# Ciclo 01 — Confundimento e Paradoxo de Simpson

> Projeto 1 de 12 do plano "um projeto a cada 15 dias" (2027).
> Janela do ciclo: 30/11/2026 a 14/12/2026.
> Apenas dados simulados ou públicos. Nenhum dado de paciente.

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

> TODO (manhã): refazer as contas à mão no caderno e anexar uma foto ou transcrição aqui.

## 4. DAG

```
Gravidade da pedra ──► Tratamento
        │                   │
        └────────► Sucesso ◄┘
```

Gravidade é causa comum de Tratamento e Sucesso, então é confundidor. Ajustar por ela **fecha o caminho de confundimento** (backdoor).

> TODO: desenhar o DAG (dagitty.net) e salvar em `figuras/dag.png`.

## 5. Quando NÃO estratificar

Se a terceira variável for **consequência** do tratamento (mediador) ou **efeito comum** de tratamento e desfecho (colisor), estratificar piora a estimativa. O mesmo padrão numérico pode pedir a análise agregada ou a estratificada: só o DAG diz qual.

> TODO: escrever 1 parágrafo com um exemplo de colisor e um de mediador.

## 6. Simulação em R

Passos:
1. Simular `gravidade` (binária) com P(grave) conhecida.
2. Simular `tratamento` dependente de `gravidade` (A mais usado nos graves).
3. Simular `sucesso` dependente de `tratamento` e `gravidade`, com efeito verdadeiro de A **conhecido**.
4. Ajustar `glm(sucesso ~ tratamento, family = binomial)` (bruto) e `glm(sucesso ~ tratamento + gravidade, ...)` (ajustado).
5. Comparar os dois coeficientes com o efeito verdadeiro usado na simulação.

> TODO: `R/01_simulacao.R` e `R/02_modelos.R`.

## 7. Resultados

> TODO: tabela com OR bruto, OR ajustado e efeito verdadeiro. Gráfico estratificado em `figuras/`.

## 8. App/painel mínimo

> TODO: Shiny com um controle deslizante para "quanto a gravidade influencia a escolha do tratamento" e a inversão aparecendo ao vivo.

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
├── dados/        # só dados simulados
├── figuras/
└── app/
```

## Referências

- Pearl, J. *Causality* (2009) e *The Book of Why* (2018).
- Charig et al. (1986), *BMJ*.
- Hernán & Robins, *Causal Inference: What If*.
