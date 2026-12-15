# Simulador de Finanças por Nicho

> **▶ Usar ao vivo:** https://simulador-de-financas-por-nicho.vercel.app/
>
> **O problema:** o dono de pequeno negócio raramente sabe quanto sobra de verdade depois do imposto — e cada nicho e regime muda a conta.
> **O que eu fiz:** um simulador gratuito, sem cadastro, que em 3 passos mostra lucro, margem, ponto de equilíbrio e compara os 4 regimes, já incluindo as fases da Reforma Tributária.
> **O que aprendi:** traduzir regra tributária (Fator R, anexos do Simples, CBS/IBS) em conta simples sem esconder as premissas — toda estimativa mostra a fonte e o aviso para validar com um contador.


Simulador gratuito de finanças para pequenas empresas, por nicho, em 3 passos. Sem cadastro, sem login.

## O que ele faz

- **29 nichos** — Top 5 por MEI ativo no Brasil (Mapa de Empresas, 2º quadrimestre de 2025), mais comércio, alimentação, serviços e transporte, além de Outro/personalizado
- **4 regimes tributários** — MEI, Simples Nacional, Lucro Presumido e Regime Regular, com comparação lado a lado
- **Fator R** — Anexo III ou V no Simples Nacional, conforme a folha de pagamento
- **Projeção de 12 meses** — com crescimento de -10% a +10% ao mês
- **Reforma Tributária (LC 214/2025)** — simulação de CBS/IBS para 2026, 2027, 2029–2032 e 2033
- **Diagnóstico financeiro** — nota de 0 a 100 e plano de ação em 3 passos
- **Simulador “E se?”** — receita, custo fixo, custo variável e contratação
- **Dashboard final** — lucro líquido, margem, imposto, ponto de equilíbrio e gráficos, com compartilhamento
- **Relatório em PDF** — download do dashboard
- **Abrir do zero** — investimento inicial, capital de giro, lucro estimado e payback
- **Preço ideal de venda** — custo, taxas e margem desejada
- **Salvar e compartilhar** — simulação em arquivo `.json` ou por código

## Como usar

Abra o arquivo `index.html` no navegador, ou use a versão publicada (GitHub Pages / Vercel).

1. Escolha o nicho
2. Informe os números (faturamento, custos fixos e variáveis, pró-labore, regime)
3. Veja o resultado no dashboard

## Exemplo

Caso padrão — Salão de beleza, Simples Nacional:

- Faturamento: R$ 8.500/mês
- Custo fixo: R$ 2.800
- Custo variável: 22%
- Imposto estimado: R$ 510 (6%)
- Lucro líquido: R$ 3.320
- Margem: 39,1%

## Aviso importante

Os resultados são **estimativas para planejamento**, não cálculos oficiais. As alíquotas do Simples Nacional e os valores de referência são de 2025. Valide com um contador antes de mudar de regime ou tomar decisões fiscais.

## Fontes

- Mapa de Empresas — 2º quadrimestre de 2025
- Lei Complementar nº 214/2025 — Reforma Tributária do Consumo (CBS/IBS e Imposto Seletivo)
- Calculadoras RTC da Receita Federal: https://github.com/ReceitaFederal

## Tecnologias

HTML, CSS e JavaScript — página única, 100% no navegador, sem servidor.

## Autor

Acácio Amorim Souza — [LinkedIn](https://linkedin.com/in/acacioamorimsouza) · [GitHub](https://github.com/Ammrim12) · [Portfólio](https://acacio-amorim.vercel.app/)
