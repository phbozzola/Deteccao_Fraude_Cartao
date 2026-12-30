# Detecção de Fraude em Cartão de Crédito (Versão Simples)

Projeto simples em Python para detectar fraudes em transações de cartão de crédito.

## Por que a acurácia engana?

A base tem **284.807 transações**, mas apenas **0,17% são fraudes** (492 casos).
Um modelo que diz "não é fraude" para tudo acerta **99,83%** das vezes, mas não encontra nenhuma fraude. Por isso, avaliamos a classe de fraude (`Class = 1`) usando:
- **Recall:** quantas fraudes reais o modelo encontrou.
- **Precisão:** das marcadas como fraude, quantas eram mesmo fraude.
- **F1-Score:** equilíbrio entre precisão e recall.

## O que foi feito no notebook

No arquivo `deteccao_fraude_simples.ipynb`:
1. **Carregamento:** leitura direta pela URL (`pd.read_csv`), sem salvar o CSV no repositório.
2. **Preparação:** `np.log1p` no valor (`Amount`), divisão treino/teste com `stratify=y` e padronização com `StandardScaler`.
3. **Modelos:** Regressão Logística e Random Forest (ambos com `class_weight='balanced'`).
4. **Avaliação:** `classification_report` e Curva Precision-Recall.
5. **Ajuste de limiar:** comparação entre limiar `0.5` e `0.3` no Random Forest para pegar mais fraudes.

## Resultados (Classe Fraude)

- **Regressão Logística** (`limiar = 0.5`): Precisão `0,0625` | Recall `0,8862` | F1 `0,1167`
- **Random Forest** (`limiar = 0.5`): Precisão `0,7557` | Recall `0,8049` | F1 `0,7795`

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook deteccao_fraude_simples.ipynb
```

Ou abra o arquivo `deteccao_fraude_simples.ipynb` direto no Google Colab e execute todas as células.
