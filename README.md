# Optimizador de bobinas

Optimización del corte de bobinas de material mediante **programación lineal entera (ILP)**,
para cubrir una serie de pedidos minimizando el desperdicio de bordes.

## Módulos

- `optimizador_ilp_v2.py` — modelo ILP principal (con PuLP): genera configuraciones de corte
  por bobina según desarrollos y pedidos, con límites de kg, cortes y cobertura.
- `optimizador_parametros.py` — búsqueda de los mejores parámetros del optimizador.
- `visualizador_bobinas.py` — representación gráfica de las soluciones (Matplotlib).

## Requisitos

```bash
pip install -r requirements.txt
```

## Nota

Este repositorio contiene solo el núcleo en Python. La interfaz Streamlit original
(`app_ilp.py`) no se incluye porque el archivo se había corrompido (contenía una página
HTML en lugar de código).
