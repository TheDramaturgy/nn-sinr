# Estimação do SINR

O objetivo deste trabalho é estimar o SINR atual com uma rede neural, usando medições do dataset [DoNext](https://gitlab.kn.e-technik.tu-dortmund.de/donext-the-dortmund-dataset/dortmund-dataset-public).

O fluxo de execução do experimento está no [notebook de estimação do SINR](notebooks/estimacao_sinr.ipynb).

## Execução

Este trabalho foi testado com python 3.11. Para instalar os requisitos, na raiz do projeto execute os seguintes comandos:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

Abra o notebook e execute as células em ordem. A célula Bash inicial clona e extrai os dados.

## Configuração

Ajuste `MODEL_PARAMS` para variar o treinamento e `VALIDATION_SIZE` para definir a fração de sessões na validação. 

`N_ROWS=None` usa o arquivo inteiro. Para uma execução menor, defina um limite de linhas. Caso queira comparar resultados entre treinos, use um nome diferente em `EXPERIMENT` para cada treino.

## Resultados

- `results/trainings.csv`: parâmetros, tempos e métricas por execução.
- `results/<EXPERIMENT>/history.csv`: MSE de treino e validação por época.

Execute a avaliação e o registro após o treinamento. As curvas podem ser refeitas pelo CSV; o gráfico de dispersão usa as previsões em memória, após fechar o notebook é necessário refazer o treinamento.
