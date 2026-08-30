# Modelos de IA — Score de Crédito

Projeto de Machine Learning em Python para prever automaticamente o score de crédito de clientes de um banco (classificado como **Ruim**, **Ok** ou **Bom**), com base em características cadastrais e financeiras.

## 📋 Sobre o projeto

A partir de uma base histórica de clientes, o projeto treina e compara dois modelos de classificação, escolhendo o de melhor desempenho para prever o score de crédito de novos clientes.

## ⚙️ Pipeline do projeto

1. **Importação da base de dados** — leitura do arquivo `clientes.csv` com pandas.
2. **Pré-processamento** — codificação de variáveis categóricas (profissão, mix de crédito, comportamento de pagamento) em valores numéricos com `LabelEncoder`, já que os modelos de Machine Learning trabalham apenas com números.
3. **Separação dos dados** — divisão entre variáveis preditoras (X) e variável alvo (y = score de crédito), e entre conjuntos de treino e teste com `train_test_split`.
4. **Treinamento dos modelos** — comparação entre dois algoritmos de classificação:
   - **Random Forest** (`RandomForestClassifier`)
   - **KNN — K-Nearest Neighbors** (`KNeighborsClassifier`)
5. **Avaliação** — comparação da acurácia dos dois modelos com `accuracy_score`, para identificar o de melhor desempenho.
6. **Novas previsões** — aplicação do modelo escolhido (Random Forest) sobre uma nova base (`novos_clientes.csv`) para prever o score de crédito de clientes ainda não classificados.

## 🛠️ Tecnologias utilizadas

- **Python**
- **pandas** — manipulação de dados
- **scikit-learn** — `LabelEncoder`, `RandomForestClassifier`, `KNeighborsClassifier`, `train_test_split`, `accuracy_score`
- **Jupyter Notebook**

## 📁 Estrutura do projeto

```
modelosIA/
├── inicial.ipynb          # Notebook com o desenvolvimento do projeto
├── gabarito.ipynb          # Notebook de referência/solução
├── clientes.csv             # Base histórica de clientes para treino/teste
└── novos_clientes.csv       # Base de novos clientes para previsão
```

## ▶️ Como executar

### Pré-requisitos
- Python instalado
- Jupyter Notebook
- Bibliotecas: `pandas`, `scikit-learn`
  ```bash
  pip install pandas scikit-learn jupyter
  ```

### Passos

1. Clone o repositório:
   ```bash
   git clone https://github.com/rui-fernando/modelosIA.git
   cd modelosIA
   ```
2. Abra o notebook:
   ```bash
   jupyter notebook inicial.ipynb
   ```
3. Execute as células em ordem para reproduzir o pipeline completo, do carregamento dos dados até a previsão de novos clientes.

## 📌 Nota

Projeto desenvolvido com fins educacionais, para prática de Machine Learning aplicado a um problema de classificação. A base de dados utilizada é de uso didático comum em cursos introdutórios de Ciência de Dados.

## 👤 Autor

Desenvolvido por [Rui Fernando](https://github.com/rui-fernando), estudante de Ciência da Computação na Universidade Estadual da Paraíba (UEPB).
