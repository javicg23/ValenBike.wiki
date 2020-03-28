La API de la que pretendemos extraer la información de las estaciones de Valenbisi, pertenece al programa de datos abiertos del Ajuntament de Valéncia.
A pesar de que todavía no sabemos si vamos a poder conseguir las credenciales necesarias para hacer las peticiones, se adjunta aquí la forma de realizar las llamadas a dicha API.

Podemos obtener información con dos llamadas diferentes:

* ### Estación más próxima con plazas libres

Requiere los datos de Latitud y Longitud del dispositivo como parámetros para realizar la llamada.

`http://mapas.valencia.es/lanzadera/gps/valenbisi/libres/{lat}/{lon}`


* ### Estación más próxima con bicis disponibles

Requiere los mismos parámetros que la llamada anterior.

`http://mapas.valencia.es/lanzadera/gps/valenbisi/disponibles/{lat}/{lon}`

En ambos casos, lo que se obtiene es un fichero .xml con la información de cada estación que coincide en cada elemento del vector. Estos elementos tienen el siguiente formato:

    [
    {"latDestino":39473681, 
    "lonDestino":-369826, 
    "distancia":2438, 
    "titulo":"APARCAMIENTOS", 
    "mensaje":"GLORIETA - PAZ\nPlazas libres: 271"}
    ]