# Proyecto-Econometria-I-CIRM

Relación entre la informalidad laboral y cobertura de pensiones no contributivas para adultos mayores en México, 2007-2024.

**Econometría I** — Facultad de Ciencias, UNAM · Semestre 2027-I  
**Alumna:** Ramírez Morales Camila Itzel

> ¿Qué relación existe entre la informalidad laboral y la cobertura de las pensiones no contributivas para adultos mayores en México durante el periodo 2007-2024?

## DATOS

**Fuentes:**

* **SNIEG:** Indicador clave: [Tasa de informalidad laboral 1 - 15 años y más](https://www.snieg.mx/cni/escenario.aspx?ind=6200100791&gen=2229&d=s&idOrden=1.1)
* **CEPAL:** Programas de México: [Pensión para Adultos Mayores (ex-programa 70 y más) (2007-2018) y Pensión para el Bienestar de las Personas Adultas Mayores (2019-)](https://dds.cepal.org/bpsnc/ps?pais=mx)

## ARCHIVO

* **Unidad de observación:** Población mexicana
* **N:** 18 observaciones
* **Periodo:** 2007 - 2024
* **Variable independiente ($X$):** Tasa de informalidad laboral promedio anual (%)
* **Variable dependiente ($Y$):** Porcentaje de cobertura de las pensiones no contributivas para adultos mayores

## Modelo econométrico

> **PensiónTotal<sub><i>t</i></sub> = &beta;<sub>0</sub> + &beta;<sub>1</sub> Informalidad<sub><i>t</i></sub> + <i>u<sub>t</sub></i>**

En donde:

* **&beta;<sub>0</sub>:** intercepto.
* **&beta;<sub>1</sub>:** representa el cambio esperado en la proporción de cobertura de las pensiones no contributivas ante un aumento de una unidad en la proporción de informalidad laboral, manteniendo constante el resto del modelo. En términos prácticos, un aumento de 0.01 en la informalidad (un punto porcentual) se asocia con un cambio de 0.01 en la cobertura.
* **<i>u<sub>t</sub></i>:** término de error.
* **<i>t</i>:** año de observación, de 2007 a 2024.

## Metodología

Se realiza un análisis estadístico y econométrico que incluye:

* Estadística descriptiva.

* Análisis gráfico de las variables.

* Correlación de Pearson.

* Regresión lineal por Mínimos Cuadrados Ordinarios (MCO).

* Pruebas de diagnóstico.

* Errores estándar robustos HAC.

* Pruebas de estacionariedad Dickey-Fuller aumentada (ADF).

* Estimación en primeras diferencias.

## Ejecución

El análisis se encuentra desarrollado en el notebook Proyecto_Econometría I - RMCI.ipynb, el cual puede abrirse y ejecutarse directamente en Google Colab.

Los datos utilizados están incorporados en el código del notebook, por lo que no es necesario cargar archivos externos para reproducir el análisis.

## Google Colab
Link: https://colab.research.google.com/drive/1CH70K8VAa8Y55KJ0_XCtfGRYUJuYxYy1
