
# UNIVERSIDAD NACIONAL ABIERTA Y A DISTANCIA
# CURSO: FUNDAMENTOS DE PROGRAMACION
# FASE 5 - EVALUACION FINAL POA
# PROBLEMA 4: VIDEOTECA DIGITAL

# Matriz de peliculas
peliculas = [
    ["Avatar", 2009, 7.8, "Ciencia ficcion"],
    ["Interestelar", 2014, 8.7, "Ciencia ficcion"],
    ["Dune", 2021, 8.0, "Ciencia ficcion"],
    ["Oppenheimer", 2023, 8.3, "Drama"],
    ["Coco", 2017, 8.4, "Animacion"],
    ["Soul", 2020, 8.0, "Animacion"],
    ["Spider-Man: No Way Home", 2021, 8.2, "Accion"]
]

# Criterios de seleccion
calificacion_minima = 8.0
anio_minimo = 2020

# Funcion para contar peliculas
def contar_peliculas(matriz, calificacion, anio):
    contador = 0

    for pelicula in matriz:
        if pelicula[2] >= calificacion and pelicula[1] >= anio:
            contador += 1

    return contador

# Mostrar resultado
total = contar_peliculas(
    peliculas,
    calificacion_minima,
    anio_minimo
)

print("TOTAL DE PELICULAS QUE CUMPLEN LOS CRITERIOS:", total)


