[Problema 5.py](https://github.com/user-attachments/files/35961825/Problema.5.py)
# Problema 5: Registro de horas trabajadas durante la semana
# Curso: Fundamentos de Programacion

def calcular_total_horas(horas):
    """Suma las horas trabajadas de lunes a viernes."""
    total = sum(horas)
    return total


def clasificar_jornada(total):
    """Clasifica la jornada segun el total semanal."""
    if total > 40:
        return "Sobretiempo"
    else:
        return "Horario estandar"


# Se crea una matriz para guardar los datos de los 4 recursos.
# Cada fila representa una persona y cada columna un dia.
dias = ["Lunes", "Martes", "Miercoles", "Jueves", "Viernes"]
matriz_horas = []
nombres = []

print("REGISTRO DE HORAS TRABAJADAS")
print("----------------------------")

for i in range(4):
    nombre = input(f"Digite el nombre del recurso {i + 1}: ")
    nombres.append(nombre)

    horas_persona = []
    print(f"Ingrese las horas trabajadas por {nombre}:")
    for dia in dias:
        while True:
            try:
                horas = float(input(f"{dia}: "))
                if horas < 0:
                    print("Las horas no pueden ser negativas. Intente de nuevo.")
                else:
                    horas_persona.append(horas)
                    break
            except ValueError:
                print("Digite un valor numerico valido.")

    matriz_horas.append(horas_persona)

print("\nRESULTADO DE HORAS SEMANALES")
print("----------------------------")

for i in range(4):
    total = calcular_total_horas(matriz_horas[i])
    jornada = clasificar_jornada(total)

    print(f"Recurso: {nombres[i]}")
    print(f"Total de horas: {total:.2f}")
    print(f"Clasificacion: {jornada}")
    print("----------------------------")
