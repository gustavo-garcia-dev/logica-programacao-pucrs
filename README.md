# Análise de Dados Meteorológicos Históricos (1961–2016)

Projeto prático desenvolvido na disciplina de **Lógica e Programação de Computadores (PUCRS)** para carregar, validar, filtrar e analisar uma série histórica de dados meteorológicos em Python.

## O que o projeto faz

- **Carregamento e validação de dados:** Lê um arquivo CSV com registros diários (de **01/1961 a 06/2016**, totalizando 20.270 registros no conjunto original), separa data em dia, mês e ano, converte os campos numéricos e aplica validações preventivas (como estrutura de colunas e faixas válidas de precipitação, umidade e vento).
- **Consulta por intervalo e variáveis:** Permite escolher mês/ano inicial e final (validando que o início não ultrapasse o fim) e filtrar a exibição por todos os dados, precipitação, temperatura ou umidade e vento.
- **Mês e ano mais chuvoso:** Agrupa a precipitação acumulada por `MM/AAAA` em todo o período e identifica o maior volume registrado (`06/1998`, com `291.10 mm`).
- **Média de temperatura mínima (2006–2016):** Calcula a média anual da temperatura mínima para um mês escolhido entre 2006 e 2016, exibe a média geral do período e gera um gráfico de barras com `matplotlib`.

## Tecnologias utilizadas

- **Python 3** (estruturas de controle, laços, funções, listas e dicionários)
- **Matplotlib** (`pyplot` para visualização gráfica)

## Como executar

1. Baixe ou clone este repositório.
2. Obtenha o arquivo `Anexo_Arquivo_Dados_Projeto_Logica_e_programacao_de_computadores.csv` e coloque-o na mesma pasta do notebook `Projeto_Fase2.ipynb`.
3. Abra o arquivo `Projeto_Fase2.ipynb` no **Google Colab** (com `matplotlib` disponível) e execute as células em sequência.
