# Raíces de Paz IA — Popayán Inteligente

Aplicación demostrativa desarrollada con Streamlit para explorar una experiencia digital de promoción turística de Popayán y el Cauca. El proyecto integra asistencia conversacional, guía por voz y exploración de atractivos mediante imágenes y mapas.

## Componentes

- **Chatbot turístico:** experiencia conversacional apoyada por Claude.
- **ROBI, guía por voz:** interacción por voz desde el navegador.
- **Mapa explorador:** consulta de atractivos y análisis de imágenes.
- **Catálogo local:** información de sitios de interés de Popayán y el Cauca.
- **Panel de reportes:** soporte para consultar información de la experiencia.

La realidad aumentada se plantea como una etapa futura y no debe considerarse una función terminada.

## Tecnologías

Python · Streamlit · Anthropic API · Google Maps API · SQLite · streamlit-mic-recorder · componentes web

## Requisitos

- Python compatible con las dependencias de `requirements.txt`.
- Clave de Anthropic para las funciones conversacionales y de visión.
- Clave de Google Maps para las funciones de búsqueda de lugares y rutas que la utilicen.
- Navegador con permisos de micrófono para la interacción por voz.

## Ejecución local

```bash
git clone https://github.com/ju26319/aplicacioncompetencia.git
cd aplicacioncompetencia
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
```

Configura las claves como variables de entorno o en los Secrets de Streamlit:

```toml
ANTHROPIC_API_KEY = "tu_clave_anthropic"
GOOGLE_MAPS_API_KEY = "tu_clave_google_maps"
```

Inicia la aplicación:

```bash
streamlit run aplicacion.py
```

## Despliegue en Streamlit Community Cloud

1. Crea una aplicación nueva y conecta este repositorio.
2. Selecciona la rama `main`.
3. Establece `aplicacion.py` como archivo principal.
4. Añade las claves requeridas en **App settings → Secrets**.
5. Despliega y valida los permisos del micrófono y las integraciones externas.

## Contexto

Prototipo para el reto de turismo inteligente en Popayán, desarrollado en el contexto de actividades de Talento Tech / hackathon Cauca.

## Consideraciones

- La disponibilidad de mapas, rutas y respuestas depende de las claves y cuotas de los servicios externos.
- La precisión de las respuestas generadas por IA no está garantizada; verifica los datos turísticos antes de utilizarlos como información oficial.
- No publiques claves API. Si una clave se expuso en algún momento, revócala y genera una nueva.
