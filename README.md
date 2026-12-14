# BookScope — Web Scraping + Streamlit

Proyecto académico de scraping y análisis de libros con **Requests, BeautifulSoup, Pandas, Plotly y Streamlit**.

## Requisitos

- Python 3.10 o superior.
- Conexión a Internet para consultar Books to Scrape.
- Instalar las dependencias:

```bash
pip install -r requirements.txt
```

## Ejecutar el scraping

Desde la carpeta raíz, ejecuta:

```bash
python scraper.py
```

Por defecto, el scraper intenta recopilar **100 libros** y guarda los resultados en `data/libros.csv`. Puedes indicar otra cantidad y el tiempo de espera entre peticiones:

```bash
python scraper.py --target-books 100 --delay 1.0
python scraper.py --target-books 150 --delay 1.5
```

El retardo mínimo permitido es de 0,5 segundos. El scraper comprueba `robots.txt`, se identifica con un User-Agent propio, recorre las páginas de categorías y evita duplicados por URL. Extrae título, precio, disponibilidad, valoración, categoría y enlaces; después limpia los datos y los guarda en CSV. No visita las fichas individuales de cada libro.

## Ejecutar el dashboard

Después de generar el CSV:

```bash
streamlit run app.py
```

El dashboard permite filtrar por categoría, precio y valoración; muestra indicadores y gráficos de precios y valoraciones; y ofrece una tabla interactiva con descarga de los resultados filtrados.

## Estructura

```text
Proyecto_Scraping_Streamlit/
├── app.py
├── scraper.py
├── requirements.txt
├── README.md
└── data/
    ├── .gitkeep
    └── libros.csv
```

El repositorio incluye `data/libros.csv` con los 100 registros recopilados para que el dashboard pueda abrirse directamente. Ejecutar el scraper vuelve a generar ese archivo.

## Ética y limitaciones

Books to Scrape es un sitio de demostración para practicar scraping. Aun así, el programa comprueba `robots.txt`, se identifica, aplica pausas y limita la cantidad solicitada. Antes de adaptar el scraper a otra web, revisa sus términos de uso y sus reglas de acceso automatizado. No recopiles datos personales ni contenido protegido sin autorización.

```bash
git add README.md
git commit -m "Update BookScope documentation"
git push origin main
```

