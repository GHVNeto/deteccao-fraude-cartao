# Como executar e entregar

## No Google Colab

1. No Colab, escolha **Arquivo → Fazer upload de notebook** e selecione `notebooks/deteccao_fraude_cartao.ipynb`.
2. Use **Ambiente de execução → Executar tudo**. A primeira célula instala XGBoost e SHAP; autorize a instalação se o Colab pedir.
3. O notebook baixa o CSV da URL do desafio. Não faça upload do CSV para o GitHub.
4. Confira se todas as células terminaram. A busca do GridSearchCV e o SHAP podem demorar.
5. Leia a tabela e os gráficos. Atualize no README as métricas reais da classe fraude, o limiar escolhido e as observações do SHAP. A tabela contém traços de propósito, pois os resultados ainda precisam ser calculados pela execução.
6. No Colab, use **Arquivo → Fazer download → Fazer download do .ipynb** para salvar uma cópia com as saídas. Substitua o arquivo do repositório por essa cópia.

## No GitHub

1. Crie um repositório público na sua conta com nome legível, por exemplo `deteccao-fraude-cartao`.
2. Envie `README.md`, `requirements.txt`, `.gitignore`, `COMO_ENTREGAR.md` e `notebooks/deteccao_fraude_cartao.ipynb` já executado e com as saídas.
3. Confirme que o CSV não foi enviado e que o notebook abre no GitHub com as tabelas e curvas visíveis.
4. Copie o endereço da página principal do repositório, no formato `https://github.com/SEU-USUARIO/deteccao-fraude-cartao`.

## No formulário do DIO

1. Cole o link da página principal do repositório no campo **Repositório do projeto**.
2. Escreva uma descrição curta, por exemplo: “Notebook em Python para detecção de fraude em cartão, com tratamento do desbalanceamento, comparação de modelos por precisão/recall/F1, ajuste de limiar e explicabilidade SHAP.”
3. Leia os termos apresentados na plataforma e marque a caixa apenas se concordar.
4. Envie pelo botão **Entregar** e confira a confirmação da plataforma.

Não envie o link do notebook isolado: o campo pede o link do repositório.
