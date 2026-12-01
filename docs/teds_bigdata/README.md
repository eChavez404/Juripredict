# TEDs de Big Data e Ciência de Dados

Notebooks, scripts e resultados das TEDs 01 a 04 da disciplina de Big Data e Ciência de Dados.
O problema tratado é **classificar a situação atual de um processo (arquivado, ativo ou suspenso)
a partir das suas movimentações**. O documento técnico final consolida as quatro etapas.

**Equipe:** Elias Chaves Sousa, Marcos Antonio Cirqueira, Kauan Leite Dos Santos e Pedro Vitor
Rocha Do Val.

**Base:** [Brazilian Legal Proceedings](https://www.kaggle.com/datasets/felipepolo/brazilian-legal-proceedings),
de Felipe Maia Polo, versão 2 (14/05/2021): 6.449 processos rotulados por advogados e cerca de
2,9 milhões de movimentações sem rótulo, das justiças estaduais de São Paulo e do Rio de Janeiro.

| Pasta | Conteúdo |
|---|---|
| `notebooks/JuriPredict_Colab.ipynb` | Notebook autocontido para o Google Colab: baixa a base, limpa, explora, treina e reproduz as 11 figuras |
| `notebooks/TED01` a `TED03` | Um notebook por etapa, que executa o script da etapa e mostra os resultados |
| `src/` | Scripts das etapas (`ted03_modelar.py` treina e avalia o modelo), testes da limpeza e dependências |
| `resultados/` | Métricas, gráficos e metadados da base tratada, sem o texto das movimentações |

**Modelo:** regressão logística sobre TF-IDF da última movimentação e das quatro anteriores.
Divisão estratificada e agrupada: 80% para desenvolvimento, com validação cruzada de 5 dobras, e
20% reservados para o teste final. No teste, F1 macro de 0,885 (IC 95%: 0,857 a 0,909), contra
0,750 da regra de palavras-chave. Treinado com processos do Rio e testado nos de São Paulo, o F1
cai para 0,300; por isso o modelo não foi integrado ao JuriPredict antes de ser validado em
processos do TRT-16.

## Como reproduzir

Os dados não ficam no repositório: a licença declarada na fonte é "Unknown", os arquivos somam
658 MB e os textos trazem nomes de partes e advogados. O script da TED 01 baixa os arquivos da
fonte, sem credencial, e confere o SHA-256 da versão usada.

```bash
cd docs/teds_bigdata
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r src/requirements.txt

python src/ted01_baixar_e_inspecionar.py   # download, integridade e estrutura
python src/ted02_limpar_e_explorar.py      # limpeza, estatísticas e gráficos
python src/ted03_modelar.py                # experimentos, teste e generalização
python -m pytest src/test_limpeza.py       # regras de limpeza
```

Os dados vão para `data/`, dentro desta pasta e fora do Git. No Colab, basta abrir
`notebooks/JuriPredict_Colab.ipynb` e executar as células em ordem.
