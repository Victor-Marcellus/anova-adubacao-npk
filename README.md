# Adubação com N, P e K e produção de ervilha

**Pergunta principal:** a adubação com nitrogênio (N), fósforo (P) e potássio (K), isolada ou combinada, altera a produção de ervilha?

Exemplo de **ANOVA com três fatores em blocos**, no estilo de um experimento agrícola.

**[Ler o relatório completo (PDF)](relatorio_anova_npk.pdf)**

## Principais resultados

- **Nitrogênio (N):** há evidência de efeito (valor-p 0,004). Parcelas com N produziram, em média, 5,6 libras a mais.
- **Fósforo (P):** não há evidência de efeito (valor-p 0,475).
- **Potássio (K):** há evidência de efeito (valor-p 0,029). Parcelas com K produziram, em média, 4,0 libras a menos.
- **Interações:** não há evidência de interação entre os nutrientes.
- **Pressupostos:** sem indício de violação (Shapiro-Wilk 0,636; Bartlett 0,861).

São resultados deste experimento, com 24 parcelas, e não uma recomendação de adubação.

## O que esta análise mostra

- Efeito de cada nutriente (N, P e K) na produção, com e sem adubação
- Interações entre os nutrientes
- Uso de blocos para separar a variação entre áreas do campo
- Verificação dos pressupostos da ANOVA (normalidade e variâncias)
- Explicação dos resultados em linguagem simples

## Dados e métodos

- **Dados:** conjunto `npk`, que acompanha o R (fonte: Venables e Ripley, *Modern Applied Statistics with S*)
- **Métodos:** ANOVA com blocos, interações de dois fatores, testes de Shapiro-Wilk e Bartlett
- **Ferramentas:** R, dplyr, ggplot2 e Quarto

## Como reproduzir

Abra `relatorio_anova_npk.qmd` no RStudio e clique em **Render**. Não é preciso baixar dados.

## Autor

Víctor Marcellus, graduando em Estatística
