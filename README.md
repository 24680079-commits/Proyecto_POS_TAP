# Proyecto_POS_TAP

# 🐞 Análisis y Corrección de Bugs en Aplicación de Gestión

##  Introducción

En este proyecto se analizó una aplicación desarrollada en Python utilizando Flet, la cual permite registrar gastos, visualizar métricas en un dashboard y consultar el historial de ventas.

El sistema contenía errores intencionales distribuidos en diferentes módulos. Algunos errores provocaban fallos visibles en la ejecución, mientras que otros generaban resultados incorrectos sin mostrar errores directos.

---

##  Objetivo

Identificar, analizar y corregir 6 errores presentes en:

* `gastos_view.py`
* `dashboard_view.py`
* `historial_view.py`

---

##  Metodología

Se ejecutó la aplicación para identificar comportamientos anómalos, posteriormente se revisó el código fuente y se corrigieron los errores detectados, validando su correcto funcionamiento.

---

#  Análisis y corrección de errores

---

##  gastos_view.py

###  Error 1: Manejo incorrecto de tipo de dato

* **Tipo de error:** Tipo de dato / Lógica

* **Descripción:**
  El campo "monto" era validado como número, pero al momento de enviarse al sistema se mantenía como texto (string).

* **Causa:**
  Aunque se realizaba la conversión con `float()`, el valor convertido no era el que se enviaba al método `registrar_gasto`.

* **Impacto:**
  Podía generar errores en cálculos posteriores o almacenamiento incorrecto de datos.

####  Código con error

```python id="7v9lq2"
self.dm.registrar_gasto(self.input_concepto.value, self.input_monto.value)
```

####  Código corregido

```python id="8n2hfj"
self.dm.registrar_gasto(self.input_concepto.value, monto)
```

---

###  Error 2: Falta de actualización de la interfaz

* **Tipo de error:** Flujo del programa / Interfaz

* **Descripción:**
  El mensaje de confirmación (SnackBar) no siempre se mostraba correctamente después de registrar un gasto.

* **Causa:**
  No se actualizaba la interfaz después de activar el componente.

* **Impacto:**
  El usuario no recibía retroalimentación visual clara.

####  Código con error

```python id="z9g3ta"
self.main_page.snack_bar.open = True
```

####  Código corregido

```python id="e1k4rp"
self.main_page.snack_bar.open = True
self.main_page.update()
```

---

##  dashboard_view.py

###  Error 3: Cálculo incorrecto de la ganancia

* **Tipo de error:** Lógica

* **Descripción:**
  La ganancia se calculaba de forma incorrecta, invirtiendo el orden de la operación.

* **Causa:**
  Se restaban las ventas a los gastos en lugar de lo contrario.

* **Impacto:**
  Los valores mostrados en el dashboard eran erróneos.

####  Código con error

```python id="9r3kls"
data['gastos_hoy'] - data['ventas_hoy']
```

#### Código corregido

```python id="7x8plm"
data['ventas_hoy'] - data['gastos_hoy']
```

---

###  Error 4: Escalado incorrecto en gráfico

* **Tipo de error:** Visual / Representación de datos

* **Descripción:**
  Las barras del gráfico no representaban correctamente la proporción entre los valores.

* **Causa:**
  Se utilizaba el valor absoluto como ancho de la barra.

* **Impacto:**
  La visualización era engañosa y poco clara.

####  Código con error

```python id="p2x8qd"
width=cant
```

####  Código corregido

```python id="n4b7yu"
width=max(4, int((cant / max_cant) * 220))
```

---

##  historial_view.py

###  Error 5: Referencia incorrecta a objeto

* **Tipo de error:** Programación Orientada a Objetos (POO)

* **Descripción:**
  Se intentaba manipular una lista como si fuera un componente de la interfaz.

* **Causa:**
  Uso de una variable local en lugar del atributo de clase `self.lista`.

* **Impacto:**
  Generaba error en tiempo de ejecución.

####  Código con error

```python id="b7k2qw"
lista = self.dm.get_historial_hoy()
lista.controls.clear()
```

####  Código corregido

```python id="c5m8zr"
self.lista.controls.clear()
```

---

###  Error 6: Formato incorrecto de datos

* **Tipo de error:** Visual / Formato

* **Descripción:**
  Los productos se mostraban como un diccionario sin formato.

* **Causa:**
  Conversión directa del diccionario a string.

* **Impacto:**
  La información era difícil de leer.

####  Código con error

```python id="x3n9vt"
detalle = str(productos)
```

####  Código corregido

```python id="k8u1dp"
detalle = ", ".join(f"{c}x {p}" for p, c in productos.items())
```

---

##  Resultados obtenidos

Después de las correcciones:

* La aplicación funciona correctamente
* Los datos se muestran de forma precisa
* Se eliminaron errores de ejecución
* Se mejoró la experiencia del usuario

---

## Conclusión

El proceso de depuración permitió identificar errores tanto evidentes como sutiles, relacionados con lógica, tipos de datos y manejo de componentes.

Esta actividad reforzó la importancia de analizar el flujo del programa, validar la información y presentar los datos de forma clara para el usuario.

---
