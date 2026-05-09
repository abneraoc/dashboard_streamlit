# Dashboard de Vendas com Streamlit :shopping_cart:

Este é um Web App de dashboard interativo desenvolvido em Python utilizando a biblioteca **Streamlit**. O objetivo da aplicação é consumir dados de uma API de vendas, processá-los e exibir métricas principais (KPIs) de forma visual e amigável.

## 🚀 Funcionalidades

- **Consumo de API Real:** Os dados são obtidos diretamente de uma API externa de produtos.
- **Cálculo de Métricas:**
  - **Receita Total:** Soma dos preços de todos os itens vendidos.
  - **Quantidade de Vendas:** Contagem total de registros na base de dados.
- **Formatação Dinâmica:** Implementação de uma função inteligente para exibir valores em escalas de "mil" ou "milhões", facilitando a leitura.
- **Visualização de Dados:** Exibição da tabela bruta de dados para exploração detalhada.

## 🧠 Lógica de Formatação de Números

A aplicação utiliza uma lógica personalizada para garantir que grandes números não poluam a interface:

```python
def formata_numero(valor, prefixo=''):
    for unidade in ['', 'mil']:
        if valor < 1000:
            return f'{prefixo} {valor:.2f} {unidade}'
        valor /= 1000
    return f'{prefixo} {valor:.2f} milhões'