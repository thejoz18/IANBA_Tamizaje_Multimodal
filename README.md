# IANBA: tamizaje multimodal y barreras para el aprendizaje

Prototipo educativo y experimental que integra cuestionarios, señales de movimiento y landmarks posturales para explorar indicadores relacionados con barreras para el aprendizaje. El proyecto no diagnostica, no sustituye una evaluación profesional y no debe utilizarse para tomar decisiones clínicas o educativas automatizadas.

**Autor del repositorio:** Jose Ramon Torres Murillo

El informe PDF se incluye en su formato original y conserva los créditos que aparecen en el propio documento.

## Contenido

| Archivo | Descripción |
| --- | --- |
| `00_IANBA_Validacion_Matematica.ipynb` | Ejercicios de validación matemática, física y geométrica relacionados con el procesamiento de señales. |
| `01_IANBA_Modelos.ipynb` | Generación de datos sintéticos, preparación, entrenamiento y comparación de modelos. |
| `02_IANBA_Simulador.ipynb` | Simulación de casos y evaluación con artefactos generados por el flujo de modelos. |
| `03_IANBA_main.ipynb` | Integración y ejecución del flujo principal. |
| `04_IANBA_Informes.ipynb` | Funciones para generar informes de resultados. |
| `05_IANBA_Graficas.ipynb` | Visualizaciones y gráficas del proyecto. |
| `06_IANBA_Canalizacion.ipynb` | Prototipo de canalización territorial, visualización de rutas y manejo experimental de información cifrada. |
| `Proyecto prototipico_IANBA.pdf` | Informe de referencia del proyecto; se conserva sin alterar. |

## Ejecución

Los notebooks están preparados principalmente para **Google Colab** y algunas celdas utilizan `google.colab` y Google Drive. Abre los cuadernos en Colab y ejecútalos en orden según el flujo que necesites:

1. Ejecuta `01_IANBA_Modelos.ipynb` para preparar datos sintéticos y generar modelos y artefactos.
2. Usa `02_IANBA_Simulador.ipynb` para explorar casos de simulación con esos artefactos.
3. Usa `04_IANBA_Informes.ipynb` y `05_IANBA_Graficas.ipynb` como módulos auxiliares del flujo integrado en `03_IANBA_main.ipynb`.
4. `00_IANBA_Validacion_Matematica.ipynb` y `06_IANBA_Canalizacion.ipynb` son cuadernos complementarios; pueden ejecutarse de forma independiente.

En un entorno Python compatible, instala las dependencias con:

```bash
python -m pip install -r requirements.txt
```

La instalación de paquetes no proporciona el módulo `google.colab`; para celdas que montan Drive o descargan archivos, ejecuta el notebook en Colab. Las rutas, archivos de entrada y artefactos requeridos pueden variar entre cuadernos.

## Alcance, datos y uso responsable

- Los resultados son experimentales y dependen de datos y supuestos del prototipo; no demuestran validez clínica, equidad en poblaciones reales ni preparación para uso en campo.
- Los indicadores o categorías relativas no equivalen a diagnósticos ni a medidas de severidad.
- No cargues datos personales, escolares, biométricos o de salud en este repositorio ni en servicios externos sin autorización, consentimiento y salvaguardas apropiadas.
- Verifica la procedencia de cada archivo de entrada antes de usarlo. Mantén supervisión humana y comunica la incertidumbre de cualquier resultado.
- La canalización y el cifrado del notebook 06 son demostrativos y no constituyen una auditoría ni una garantía de seguridad para datos reales.

## Créditos y atribución

La autoría indicada arriba corresponde a este repositorio. El informe PDF conserva las atribuciones y créditos originales impresos en sus páginas.
