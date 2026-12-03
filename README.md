# -programa-python-Franker"""
Universidad Nacional Abierta y a Distancia - UNAD
Curso: Fundamentos de Programación (213022)
Fase 5 - Evaluación Final POA
Problema 5: Horas trabajadas por semana y clasificación de la jornada laboral
"""

# ---------------------------------------------------------------
# Constantes
# ---------------------------------------------------------------
UMBRAL_HORAS = 40  # más de 40 horas semanales = sobretiempo

# ---------------------------------------------------------------
# Matriz de datos
# Formato por fila: [Nombre, Lunes, Martes, Miércoles, Jueves, Viernes]
# ---------------------------------------------------------------
horas_equipo = [
    ["Ana",    8, 8, 9, 8, 9],
    ["Carlos", 8, 8, 8, 8, 8],
    ["Laura",  9, 10, 8, 9, 9],
    ["Miguel", 7, 8, 6, 8, 7],
]


# ---------------------------------------------------------------
# Módulo (función) principal
# ---------------------------------------------------------------
def calcular_jornada(registro):
    """
    Recibe una fila de la matriz [Nombre, L, M, X, J, V] y retorna
    una tupla (total_horas, clasificacion).
    """
    total = 0
    # Se recorren solo las posiciones 1 a 5 (las horas de cada día);
    # la posición 0 es el nombre.
    for i in range(1, len(registro)):
        total = total + registro[i]

    if total > UMBRAL_HORAS:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario estándar"

    return total, clasificacion


# ---------------------------------------------------------------
# Programa principal
# ---------------------------------------------------------------
def main():
    print("=" * 56)
    print("   INFORME DE HORAS SEMANALES TRABAJADAS")
    print("=" * 56)
    print(f"{'Recurso':<12}{'Total horas':>12}   {'Clasificación'}")
    print("-" * 56)

    for fila in horas_equipo:
        nombre = fila[0]
        total, clasificacion = calcular_jornada(fila)
        print(f"{nombre:<12}{total:>12}   {clasificacion}")

    print("=" * 56)


main()

Mi primer repositorio en GitHub
[problema5_horas_semanales.py](https://github.com/user-attachments/files/35777829/problema5_horas_semanales.py)
