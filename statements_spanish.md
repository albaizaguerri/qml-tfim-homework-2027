# Modelo de Ising en campo transversal (TFIM) con DMRG y Quimb

Este repositorio recoge la implementación y el análisis de los enunciados de la práctica sobre el modelo de Ising en campo transversal (*transverse-field Ising model*) resuelto con DMRG en **Quimb**, junto con la construcción y comparación de kernels. A continuación se incluyen los parámetros iniciales, las preguntas traducidas al castellano y los criterios de evaluación.

## Parámetros iniciales

- **Longitud de la cadena:** $L = 12$ *(cadenas más pequeñas también son válidas)*
- **Acoplamiento:** $j = 1$
- **Campos transversales:** $0.2$, $0.5$ y $0.8$
- **Dimensiones de enlace (*bond dimensions*):** $4$ y $8$
- **Tolerancia del solver:** $10^{-5}$
- **Presupuesto inicial:** $10$ barridos (*sweeps*)

---

## Enunciados detallados

### 1. Hamiltoniano e instancias (10 pts)

- **1.1 (5 pts):** Define el hamiltoniano, las condiciones de contorno y la convención de Quimb; explica los términos en competencia.
  - *Criterio observable:* Ecuación y definiciones de parámetros.
- **1.2 (5 pts):** Construye las instancias A, B y C con campos $0.2$, $0.5$ y $0.8$, manteniendo fijos $L$ y $j = 1$.
  - *Criterio observable:* Tabla de instancias.

### 2. Simulaciones DMRG (25 pts)

- **2.1 (15 pts):** Ejecuta DMRG con la dimensión de enlace mayor ($8$) para A, B y C; registra la energía por sitio, el valor esperado de Pauli-X central y la convergencia.
  - *Criterio observable:* Tres filas de simulación.
- **2.2 (10 pts):** Repite B con la dimensión de enlace menor ($4$); explica capacidad frente a convergencia.
  - *Criterio observable:* Figura de energía frente a dimensión de enlace y comparación.

### 3. Características y matriz de Gram (20 pts)

- **3.1 (10 pts):** Usa la energía por sitio y el valor esperado de Pauli-X central como las dos características, en orden A/B/C.
  - *Criterio observable:* Tabla de características $3 \times 2$.
- **3.2 (10 pts):** Calcula la matriz de Gram $K = FF^T$ y comenta qué propiedades de los estados captura esta representación.
  - *Criterio observable:* Matriz $3 \times 3$ y fórmula.

### 4. Comprobaciones y gráfico del kernel (15 pts)

- **4.1 (5 pts):** Verifica forma, simetría y autovalores dentro de la tolerancia numérica.
  - *Criterio observable:* Autovalores y comprobaciones.
- **4.2 (10 pts):** Grafica $K$ y compara AB, BC y AC; explica las escalas y normas de las características.
  - *Criterio observable:* Mapa de calor etiquetado e interpretación.

### 5. Kernel gaussiano de referencia y comparación (15 pts)

- **5.1 (5 pts):** Calcula el kernel gaussiano de campo con $\sigma = 0.3$.
  - *Criterio observable:* Matriz de referencia $3 \times 3$.
- **5.2 (10 pts):** Compara el kernel de observables normalizado con la referencia gaussiana en las mismas instancias y con la misma escala de color.
  - *Criterio observable:* Mapas de calor emparejados e interpretación.

### 6. Conclusiones y discusión crítica (15 pts)

- **6.1 (5 pts):** Explica la dependencia del campo, los efectos de la dimensión de enlace y la información que aporta el kernel.
  - *Criterio observable:* Tres conclusiones basadas en evidencia.
- **6.2 (10 pts):** Discute el tamaño finito, la aproximación, la elección de características, los recursos y la evidencia necesaria para establecer ventaja cuántica.
  - *Criterio observable:* Discusión crítica.

---

## Criterios de evaluación y puntuación

| Pregunta | Criterio observable | Puntos |
| --- | --- | ---: |
| 1.1 | Ecuación y definiciones de parámetros | 5 |
| 1.2 | Tabla de instancias | 5 |
| 2.1 | Tres filas de simulación | 15 |
| 2.2 | Figura de energía frente a dimensión de enlace y comparación | 10 |
| 3.1 | Tabla de características $3 \times 2$ | 10 |
| 3.2 | Matriz $3 \times 3$ y fórmula | 10 |
| 4.1 | Autovalores y comprobaciones | 5 |
| 4.2 | Mapa de calor etiquetado e interpretación | 10 |
| 5.1 | Matriz de referencia $3 \times 3$ | 5 |
| 5.2 | Mapas de calor emparejados e interpretación | 10 |
| 6.1 | Tres conclusiones basadas en evidencia | 5 |
| 6.2 | Discusión crítica | 10 |
| | **Total** | **100** |