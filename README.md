# Trabajo-pr-ctico-N-3-de-Computaci-n-III
# código script utilizado para generar la versión mejorar el grafico anteriormente mostrado en el documento
# Para que el codigo funcione instale la libreria pandas
import pandas as pd
import plotly.graph_objects as go

# 1. Backend: Manipulación de DataFrames estructurados en Pandas
data = {
    'Canal': ['Presencial', 'Telefónico', 'Web Chat', 'E-mail', 'App Móvil', 'WhatsApp', 'Otros'],
    'Porcentaje': [28, 22, 15, 12, 8, 7, 3]
}
df = pd.DataFrame(data).sort_values(by='Porcentaje', ascending=True)

# 2. Mapeo del color: Gris neutro para datos secundarios, Azul para el destacado
df['Color'] = ['#cbd5e0'] * len(df)
df.loc[df['Canal'] == 'Presencial', 'Color'] = '#2b6cb0'

# 3. Renderización interactiva con Plotly (Anulando división de la atención)
fig = go.Figure(go.Bar(
    x=df['Porcentaje'],
    y=df['Canal'],
    orientation='h',
    marker_color=df['Color'],
    text=df.apply(lambda row: f" {row['Canal']}: {row['Porcentaje']}%", axis=1),
    textposition='outside', # CRUCIAL: Coloca la taxonomía directo junto a la geometría
))

# 4. Diseño minimalista (Eliminación de bordes, fondos y grillas)
fig.update_layout(
    title="<b>Distribución de Canales de Atención (%)</b><br><span style='font-size:12px;color:#718096;'>Prototipo interactivo libre de leyendas remotas</span>",
    plot_bgcolor='rgba(0,0,0,0)',
    paper_bgcolor='rgba(0,0,0,0)',
    showlegend=False, # Erradicación total de leyendas flotantes
    xaxis=dict(showgrid=False, zeroline=False, showticklabels=False),
    yaxis=dict(showgrid=False, zeroline=False, showticklabels=False), # El texto integrado hace innecesario el eje Y tradicional
    margin=dict(l=20, r=100, t=60, b=20)
)

# Guardar o renderizar
fig.show()
