# final-problema-1
Una matriz almacena datos de sesiones de clientes con el formato: [ID Cliente, Duración (segundos), Eventos Clics]. para clacificar el nivel de compromiso alto, medio o bajo 
# [ID Cliente, Duración (segundos), Eventos Clics]

sesiones = [
    [101, 240, 12],
    [102, 45, 2],
    [103, 120, 5],
    [104, 300, 15],
    [105, 70, 1],
    [106, 180, 7]
]

# -----------------------------------------------------
# FUNCIÓN PARA CLASIFICAR EL COMPROMISO
# -----------------------------------------------------

def calcular_compromiso(duracion, clics):
    """
    Determina el nivel de compromiso
    según duración y cantidad de clics.
    """

    if duracion > 180 and clics > 8:
        return "Alto"

    elif duracion < 60 or clics < 3:
        return "Bajo"

    else:
        return "Medio"


# -----------------------------------------------------
# FUNCIÓN PARA GENERAR EL INFORME
# -----------------------------------------------------

def generar_informe(lista_sesiones):

    print("\n========== INFORME FINAL ==========\n")

    total_alto = 0
    total_medio = 0
    total_bajo = 0

    for sesion in lista_sesiones:

        id_cliente = sesion[0]
        duracion = sesion[1]
        clics = sesion[2]

        clasificacion = calcular_compromiso(duracion, clics)

        # Contadores
        if clasificacion == "Alto":
            total_alto += 1

        elif clasificacion == "Medio":
            total_medio += 1

        else:
            total_bajo += 1

        # Mostrar resultados individuales
        print(f"Cliente: {id_cliente}")
        print(f"Duración: {duracion} segundos")
        print(f"Clics: {clics}")
        print(f"Compromiso: {clasificacion}")
        print("-" * 35)

    # Resumen final
    print("\n========== RESUMEN ==========")
    print(f"Sesiones con compromiso ALTO : {total_alto}")
    print(f"Sesiones con compromiso MEDIO: {total_medio}")
    print(f"Sesiones con compromiso BAJO : {total_bajo}")


# -----------------------------------------------------
# EJECUCIÓN DEL PROGRAMA
# -----------------------------------------------------

if __name__ == "__main__":
    generar_informe(sesiones) 
