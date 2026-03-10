# ecommerce-estatistica-dash
Dashboard interativo em Python (Pandas + Plotly Dash) para analisar dados de um e-commerce, explorando preço, avaliações, volume de vendas e marcas por meio de gráficos de bolha, pizza, linha, 3D, barra e histograma, desenvolvido como projeto prático do curso de Análise de Dados da EBAC.


import plotly.express as px
import pandas as pd
from dash import Dash, html, dcc

# 1) Ler o CSV
df = pd.read_csv('ecommerce_estatistica (2).csv')

# 2) Gráficos

# Histograma – distribuição de Preço
fig_hist = px.histogram(
    df,
    x='Preço',
    nbins=30,
    title='Distribuição de Preço'
)

# Pizza – participação por Gênero
fig_pizza = px.pie(
    df,
    names='Gênero',
    title='Participação por Gênero',
    hole=0.2
)

# Bolha – Preço vs Qtd_Vendidos, tamanho pela Nota, cor por Marca
fig_bolha = px.scatter(
    df,
    x='Preço',
    y='Qtd_Vendidos',
    size='Nota',
    color='Marca',
    hover_name='Título',
    size_max=40,
    title='Preço vs Quantidade Vendida por Marca'
)

# Linha – Preço ordenado vs Nota
df_linha = df.sort_values('Preço')
fig_linha = px.line(
    df_linha,
    x='Preço',
    y='Nota',
    title='Nota em função do Preço (ordenado)'
)

# 3D – Preço, Nota e Qtd_Vendidos
fig_3d = px.scatter_3d(
    df,
    x='Preço',
    y='Nota',
    z='Qtd_Vendidos',
    color='Marca',
    title='Preço, Nota e Quantidade Vendida (3D)'
)

# Barra – preço médio por Marca (top 10)
top_marcas = (
    df.groupby('Marca', as_index=False)['Preço']
      .mean()
      .sort_values('Preço', ascending=False)
      .head(10)
)

fig_barra = px.bar(
    top_marcas,
    x='Marca',
    y='Preço',
    title='Top 10 Marcas por Preço Médio',
    color='Preço',
    color_continuous_scale=px.colors.sequential.Blues
)
fig_barra.update_layout(
    xaxis_title='Marca',
    yaxis_title='Preço médio'
)

# 3) App Dash
app = Dash(__name__)

app.layout = html.Div([
    html.H1('Dashboard Estatística de E-commerce'),
    dcc.Graph(figure=fig_hist),
    dcc.Graph(figure=fig_pizza),
    dcc.Graph(figure=fig_bolha),
    dcc.Graph(figure=fig_linha),
    dcc.Graph(figure=fig_3d),
    dcc.Graph(figure=fig_barra),
])

if __name__ == '__main__':
    app.run(debug=True, port=8050)
