# Detecção de fraude em transações de cartão

Projeto de classificação binária para identificar transações fraudulentas em uma base altamente desbalanceada. O foco é avaliar a classe fraude com precisão, recall e F1, pois a acurácia isolada pode ser alta mesmo quando o modelo encontra poucas fraudes.

## Dataset

O notebook lê a base diretamente da URL fornecida no desafio:

`https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`

O CSV não deve ser incluído no repositório. A base tem 284.807 transações e 31 colunas; foram encontradas 492 fraudes (0,1727%). `V1` a `V28` são componentes transformados por PCA e não têm interpretação direta como variáveis originais. `Time`, `Amount` e `Class` mantêm seus nomes originais.

## Como executar

1. Abra o Google Colab e escolha **Arquivo → Fazer upload de notebook**.
2. Envie `notebooks/deteccao_fraude_cartao.ipynb`.
3. Selecione **Ambiente de execução → Executar tudo**. A primeira célula instala XGBoost e SHAP.
4. Aguarde o download dos dados, o treinamento e a busca de hiperparâmetros.
5. Salve o notebook com as saídas e publique-o no repositório.

Também é possível instalar as dependências de `requirements.txt` e abrir o notebook com Jupyter localmente.

## Preparação e avaliação

- Aplicamos `np.log1p` ao valor da transação (`Amount`) e separamos 80% para treino e 20% para teste com `stratify`, mantendo a proporção de fraude.
- Comparamos regressão logística com padronização, Random Forest com `class_weight='balanced'` e XGBoost com `scale_pos_weight` calculado no treino.
- Avaliamos precision, recall e F1 da classe fraude, ROC-AUC, average precision, relatórios, matrizes de confusão e curvas ROC e precisão-recall.
- Comparamos os limiares 0,50 e 0,30 no XGBoost e executamos GridSearchCV com validação cruzada estratificada, selecionando pelo recall.
- Medimos importância por permutação e usamos SHAP em uma amostra para observar influência global e explicar uma previsão individual.

## Resultados no conjunto de teste

O teste teve 56.962 transações, incluindo 98 fraudes. As métricas abaixo são da classe fraude (`Class=1`).

| Modelo/configuração | Precisão fraude | Recall fraude | F1 fraude |
|---|---:|---:|---:|
| Regressão logística, limiar 0,50 | 0,0603 | 0,9184 | 0,1131 |
| Random Forest, limiar 0,50 | 0,9383 | 0,7755 | 0,8492 |
| XGBoost inicial, limiar 0,50 | 0,4550 | 0,8776 | 0,5993 |
| XGBoost inicial, limiar 0,30 | 0,2876 | 0,8980 | 0,4356 |
| XGBoost ajustado, limiar 0,50 | 0,1317 | 0,8980 | 0,2298 |
| XGBoost ajustado, limiar 0,30 | 0,0578 | 0,9184 | 0,1088 |

O Random Forest teve o maior F1 e a maior precisão, com recall de 0,7755. O XGBoost inicial no limiar 0,30 foi usado como exemplo de ajuste voltado a recall: comparado com o limiar 0,50, encontrou 88 em vez de 86 das 98 fraudes. Isso reduziu as fraudes perdidas de 12 para 10 e aumentou os falsos positivos de 103 para 218. A precisão caiu de 0,4550 para 0,2876 e o F1 de 0,5993 para 0,4356. Assim, a escolha ilustra o custo de buscar mais recall; o Random Forest é uma alternativa quando precisão e F1 pesam mais.

O GridSearchCV escolheu `learning_rate=0.05`, `max_depth=3` e `n_estimators=150`, com recall médio de 0,8681 na validação cruzada do treino. No teste, o XGBoost ajustado atingiu recall de 0,8980 no limiar 0,50 e 0,9184 no limiar 0,30, com queda forte de precisão. Os números de validação e teste representam etapas distintas.

## Explicabilidade

Na importância por permutação medida pela queda de average precision, as variáveis com maior influência foram `V4` (0,1041), `V12` (0,1038), `V10` (0,1017) e `V14` (0,0947). No gráfico SHAP global, essas componentes também aparecem entre as influências mais fortes. Como `V1` a `V28` passaram por PCA, o resultado mostra quais componentes pesam no modelo, sem atribuir significado de negócio à variável original.

Na explicação local exibida, `V4`, `V8` e `V16` contribuíram para reduzir a saída do modelo; `Amount_log` contribuiu modestamente para aumentá-la. Trata-se de uma previsão específica selecionada da amostra de teste, não de uma regra geral nem de uma relação causal.

## Decisões e limitações

O limiar 0,30 foi escolhido para mostrar o compromisso entre recuperar mais fraudes e gerar mais falsos alertas. A escolha depende dos custos operacionais: o teste demonstra que aumentar o recall pode reduzir precisão e F1. A busca de hiperparâmetros ocorreu no treino; o teste foi usado para comparação final. Os resultados são didáticos e não devem ser usados isoladamente para bloquear transações reais.

Em relação ao fluxo sugerido pela Expert, o notebook reúne transformações e estimadores em pipelines, seleciona hiperparâmetros por recall e acrescenta importância por permutação e explicações SHAP com amostragem.

## Estrutura

```text
.
├── notebooks/
│   └── deteccao_fraude_cartao.ipynb
├── README.md
└── requirements.txt
```
