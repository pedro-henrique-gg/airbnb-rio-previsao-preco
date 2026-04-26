# Airbnb Rio de Janeiro — Previsão de Preço de Imóveis

Esse projeto consiste em um modelo treinado com uma base de dados do Airbnb de 2018 até 2020 para poder prever preços de imóveis aproximadamente.

### Contexto

O objetivo do projeto foi treinar um modelo de previsão, já baseado em modelos existentes como o RandomForest, para pessoas comuns que tenham um imóvel e queiram anunciá-lo no Airbnb possam ter uma estimativa de quanto deveriam cobrar em seu imóvel. Ou até mesmo para pessoas que queiram alugar um Airbnb e possam verificar o preço do lugar que estão querendo ficar para ter uma ideia de preço. O alcance deste modelo está restrito ao estado (e preferencialmente a cidade) do Rio de Janeiro, já que a base de dados contém apenas informações desse lugar.

### Bibliotecas utilizadas

Para instalar elas você pode usar o comando ```pip install -r requirements.txt``` com o arquivo requirements desse repositório.

- pandas==3.0.2
- matplotlib==3.10.8
- seaborn==0.13.2
- plotly==6.7.0
- scikit-learn==1.8.0
- joblib==1.5.3
- streamlit==1.56.0
- numpy==2.3.5

### Instalação

Para usar o modelo basta você baixar a base de dados do site Kaggle que estará logo abaixo nesse arquivo e utilizar ela com o arquivo jupyter que está neste repositório (projeto_airbnb.ipynb), também podendo seguir a lógica por trás da construção do modelo. 

Para utilizar o arquivo ```app.py``` (o que de fato irá criar a interface para usar o modelo) você precisa já ter feito todas as etapas do arquivo ```projeto_airbnb.ipynb```. Após isso você acessará o terminal e usará o comando ```streamlit run app.py```, o que irá abrir uma guia no seu navegador com a interface pronta para você usufruir.

### Créditos

- Projeto desenvolvido com base no trabalho do usuário do Kaggle Allan Bruno pela base de dados e a ideia do projeto.

- Perfil do Allan: https://www.kaggle.com/code/allanbruno/helping-regular-people-price-listings-on-airbnb
- Base de dados usada nesse projeto: https://www.kaggle.com/allanbruno/airbnb-rio-de-janeiro