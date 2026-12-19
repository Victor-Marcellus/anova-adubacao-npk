# Adubação com N, P e K e produção de ervilha

**Pergunta principal:** a adubação com nitrogênio (N), fósforo (P) e potássio (K), isolada ou combinada, altera a produção de ervilha?

Exemplo de **ANOVA com três fatores em blocos**, no estilo de um experimento agrícola.

**[Ler o relatório completo (PDF)](relatorio_anova_npk.pdf)**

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
