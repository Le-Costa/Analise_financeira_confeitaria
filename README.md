# Análise financeira: Confeitaria Flor de Açúcar

Projeto ficticio de consultoria de dados para uma pequena confeitaria (cliente fictícia), do primeiro contato com a dona até a entrega de um painel financeiro no Google Sheets.

Os dados chegaram **como uma cliente de verdade mandaria**: extratos em formatos diferentes, arquivos duplicados, um mês faltando, uma planilha de caixa feita à mão e contas pessoais misturadas com as da empresa. O trabalho foi tratar, conferir e categorizar tudo isso, tomar decisões de negócio registradas uma a uma e transformar o resultado em respostas simples para a dona.

> Empresa, pessoas, CNPJ e contas são fictícios. Os dados foram gerados para o exercício, com problemas plantados de propósito.

---

## O problema

A Mariana, dona da confeitaria, não pediu "um dashboard". Ela trouxe quatro perguntas:

1. **Estou ganhando dinheiro?** O contador diz que houve ~R$ 70 mil de lucro em 2025, mas o dinheiro não aparece na conta.
2. **Para onde está indo o dinheiro?**
3. **O iFood vale a pena?**
4. **Aguento contratar mais uma pessoa para o fim de ano?**

E ela queria algo simples, que abrisse no celular.

---

## O que a cliente mandou

| Fonte                                 | Conteúdo                     | Problemas encontrados                                                                                                                                                                            |
| ------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extratos PagBank (22 arquivos)        | Conta PJ, jan/2025 a out/2026 | Mês baixado duas vezes, lançamentos de julho dentro do arquivo de junho, um mês com layout diferente (sem saldo, ponto decimal, data `aaaa-mm-dd`, sinal duplicado), setembro/2025 faltando |
| Maquininha (2 relatórios)            | 20.409 vendas                 | Layout, separador, decimal, datas e rótulos diferentes entre os anos ("Credito" × "Crédito", status com nomes distintos)                                                                      |
| Controle de caixa (planilha da irmã) | Dinheiro do balcão           | Duas abas com estruturas diferentes, datas em 3 formatos, valores com "R$", linhas de total, uma semana colada duas vezes, duas semanas de julho sem registro                                    |
| Relatório de repasses do iFood       | 74 repasses semanais          | Período sem ano, virada de ano                                                                                                                                                                  |
| DRE do contador (2025)                | Lucro anual                   | Usado como referência de comparação                                                                                                                                                           |

---

## Como foi feito

**Stack:** Python (pandas) em Jupyter Notebook · Google Sheets

### Camadas dos dados

```
originais  →  tratados  →  categorizados  →  painel
(intocados)   (limpeza      (decisões de      (tabelas prontas
              técnica)      negócio)          para o Sheets)
```

Separar a limpeza técnica das decisões de negócio permite mudar uma decisão (por exemplo, a divisão das compras do mercado) sem refazer o tratamento.

### Etapas

1. **Diagnóstico:** abrir tudo sem mexer, listar problemas e escrever as perguntas para a cliente.
2. **Tratamento de cada fonte:** leitura de tudo como texto (`dtype=str`) e conversão de tipos uma única vez, com uma regra por formato. Funções próprias para verificar decimais, sobreposição de meses e falhas de conversão.
3. **Conferência do saldo do banco:** dois testes por mês, para garantir que nenhum lançamento faltou ou sobrou:
   - **interno:** saldo inicial + lançamentos = saldo final;
   - **continuidade:** saldo inicial do mês = saldo final do mês anterior.
4. **Categorização:** as 93 descrições do extrato foram reduzidas a famílias (operação + contraparte) e classificadas com uma tabela de regras em código, reaproveitável no mês seguinte. O resultado são 8 naturezas, que separam o que entra no lucro do que só mexe no caixa.
5. **Receita sem contagem dupla:** uma "fonte da verdade" para cada tipo de venda. Os repasses do banco foram tratados como transferência e conferidos com a fonte original.
6. **Conciliação do caixa físico:** vendas em dinheiro − saídas − depósitos = dinheiro na gaveta.
7. **Tabelas do painel:** DRE mensal, saídas por categoria, ponte do lucro ao caixa, iFood e projeção do saldo.

### Conferências que fecharam

- Saldo do banco: diferença **0,00** em todos os 22 meses e em todas as viradas de mês.
- Repasses da maquininha (pix, débito e crédito): batem **dia a dia** com as vendas.
- iFood: **74 de 74** repasses batem em data e valor com o extrato.
- Caixa físico: a gaveta **nunca fica negativa**, o que mostra que a planilha manual é confiável.
- Ponte lucro → caixa: resíduo **menor que 1%** do lucro.
- Lucro de 2025: **~3,5%** de diferença do contador, com as causas identificadas.

### Decisões principais

Cada decisão está documentada no [registro de decisões](docs/registro_de_decisoes.md), com as opções consideradas e o motivo da escolha. Alguns exemplos:

- **Gastos pessoais pagos pela conta da empresa** foram reclassificados, não excluídos, para o painel continuar batendo com o saldo do banco.
- **Pró-labore × retiradas:** o PIX fixo mensal para a dona é custo da operação; os valores avulsos são retiradas, fora do lucro.
- **Empréstimo:** só os juros entram no lucro; a devolução aparece na visão de caixa. A compra dos fornos entra como investimento, com depreciação mensal (mesma taxa usada pelo contador).
- **Mês sem registro no caixa:** as vendas em dinheiro foram estimadas pelos depósitos do período, como valor mínimo, e marcadas como estimadas.
- **Recomendações sem veredito:** o painel mostra os números do iFood e da contratação, e a decisão fica com a dona.

---

## O painel

Planilha no Google Sheets com 8 abas, pensada para quem não tem familiaridade com gráficos e vai abrir no celular:

| Aba                      | Responde                                                        |
| ------------------------ | --------------------------------------------------------------- |
| Resumo                   | Os números principais em uma tela                              |
| Lucro mês a mês        | "Estou ganhando dinheiro?"                                      |
| Para onde vai o dinheiro | "Para onde está indo o dinheiro?"                              |
| Detalhe das saídas      | Todas as categorias, com filtro                                 |
| Lucro x caixa            | Por que o lucro não aparece na conta                           |
| iFood                    | "O iFood vale a pena?"                                          |
| Fim de ano               | "Aguento contratar?" (saldo previsto com e sem a contratação) |
| Dados                    | Todos os lançamentos classificados                             |

As abas são calculadas por fórmulas a partir da aba Dados. Na atualização mensal, basta acrescentar os lançamentos novos.

<!-- Coloque aqui prints do painel, por exemplo: ![Resumo](imagens/resumo.png) -->

---

## Perguntas da Mariana respondidas

### 1. "Estou ganhando dinheiro?"

**Sim.** A confeitaria teve lucro de **R$ 68.260  em 2025** e de **R$ 58.185 de janeiro a outubro de 2026**, com margem de **12,2%** nos dois períodos: cerca de R$ 12 de cada R$ 100 vendidos.

O lucro calculado para 2025 ficou **~3,5% abaixo do valor do contador** (R$ 70,8 mil). A diferença vem de detalhes de classificação (como o gás e a parte do mercado usada na loja) e da estimativa conservadora das vendas de julho.

Janeiro e fevereiro são os meses mais fracos todo ano e foram os únicos com prejuízo (fev/25, jan/26 e fev/26). Dezembro é o mês mais forte.

### 2. "Por que o lucro não aparece na conta?" e "Para onde está indo o dinheiro?"

Em 2025, o dinheiro que a confeitaria gerou (lucro + depreciação, ~R$ 71,5 mil) foi para:

| Para onde foi                                                                   | 2025             |
| ------------------------------------------------------------------------------- | ---------------- |
| Retiradas além do pró-labore e contas de casa pagas pela empresa              | R$ 45.006 (~2/3) |
| Vendas de dezembro que só caíram em janeiro, dinheiro na gaveta e chargebacks | R$ 15.268        |
| Compra dos fornos, descontando o empréstimo                                    | R$ 10.575        |
| Ficou na conta                                                                  | R$ 88            |

Por isso o saldo do banco terminou 2025 praticamente igual ao começo, mesmo com lucro.

Entre os custos da operação, os maiores são matéria-prima (~1/3 de tudo o que sai da conta), folha de pagamento, aluguel, pró-labore e impostos.

Os aportes que a Mariana fez em jan/26 e fev/26 (R$ 11 mil) cobriram o aperto sazonal desses meses: as vendas caem quase pela metade e boa parte dos custos é fixa. Em 2025, o mesmo aperto foi coberto pelo saldo do início do ano e pelo empréstimo.

### 3. "O iFood vale a pena?"

De cada **R$ 100 vendidos**, depois de pagar a taxa e os ingredientes:

| Canal                | Taxa   | Sobra            |
| -------------------- | ------ | ---------------- |
| Balcão (maquininha) | ~2,1%  | **~R$ 59** |
| iFood                | ~23,2% | **~R$ 38** |

O iFood ainda deixa dinheiro, mas bem menos por venda que o balcão. A decisão de manter, reduzir ou trocar o canal fica com a Mariana. O custo dos ingredientes é estimado pela média da confeitaria (~38,6% das vendas) e não inclui embalagens especiais de entrega nem o tempo da equipe com os pedidos.

### 4. "Aguento contratar mais uma pessoa para o fim de ano?"

A projeção parte do saldo de **R$ 41.954 em 31/10/2026** e repete o movimento do mesmo período do ano anterior, sem aportes:

| Cenário                                                      | Menor saldo previsto até fev/2027 |
| ------------------------------------------------------------- | ---------------------------------- |
| Sem contratação                                             | **R$ 35.268**                |
| Com contratação (~R$ 2 mil, de dez a jan) | **R$ 33.268** |                                    |

A queda de janeiro e fevereiro acontece nos dois cenários, e a contratação custa cerca de R$ 2 mil a mais. Se as vendas forem menores ou as retiradas maiores que no ano anterior, o saldo fica mais baixo do que o previsto.

---

## Estrutura do repositório

```
Analise_financeira_confeitaria/
├── Dados/
│   ├── originais/        # arquivos como a cliente mandou
│   ├── tratados/         # bases limpas e categorizadas (CSV, formato BR)
│   └── painel/           # Excel exportado para o Google Sheets
├── notebooks/
│   ├── base_extratos.ipynb        # tratamento dos extratos
│   ├── conferencia_saldo.ipynb    # conferência do saldo mês a mês
│   ├── vendas_maquininha.ipynb    # tratamento das vendas da maquininha
│   ├── controle_caixa.ipynb       # tratamento da planilha de caixa
│   ├── ifood.ipynb                # tratamento dos repasses do iFood
│   ├── tabela_de_natureza.ipynb   # categorização (tabela de regras e naturezas)
│   ├── analise_aportes.ipynb      # análise dos aportes da sócia
│   └── analise_receita.ipynb      # receita, conciliação do caixa e tabelas do painel
├── docs/
│   ├── registro_de_decisoes.md
│   └── conversa_whatsapp_mariana.txt
└── README.md
```

---

## Aprendizados

- Em dados de pequenas empresas, **a parte técnica é a menor**. O que mais pesou foi decidir o que é receita, o que é da casa e o que é da loja, e registrar o porquê.
- **Conciliar antes de analisar:** cada fonte foi conferida com outra antes de entrar no painel, e isso revelou erros que nenhum gráfico mostraria (rótulos diferentes entre anos, mês faltando, semana colada em dobro).
- **Uma tabela de regras em vez de classificar linha por linha** torna a atualização mensal possível sem retrabalho.
- Para uma cliente não técnica, **a ferramenta certa é a que ela vai abrir**. Por isso a escolha foi o Google Sheets, e não o Power BI.

---

**Letícia Costa** · Analista de Dados
[LinkedIn](https://www.linkedin.com/in/leticiakistenmacher) · [GitHub](https://github.com/Le-Costa)
