# 1. Entrada de datos (El programa te pregunta)
nombre = input("Ingresa tu nombre: ")
apellido = input("Ingresa tu apellido: ")
edad = input("Ingresa tu edad: ")
pais = input("Ingresa tu país: ")
genero = input("Ingresa tu género: ")

# 2. El saludo procesado (El programa te devuelve el saludo)
def generar_saludo(n, a, e, p, g):
    # Aquí unimos el nombre y apellido para el saludo final
    return f"¡Hola Mundo! Mi nombre es {n} {a}. Tengo {e} años, soy de {p} y mi género es {g}. ¡Es un gusto saludarte!"

# 3. Ejecución
print("\n--- Procesando tu saludo ---")
print(generar_saludo(nombre, apellido, edad, pais, genero))
