La API de la que pretendemos extraer la información de las estaciones de Valenbisi, pertenece al programa de datos abiertos del Ajuntament de Valéncia.
A pesar de que todavía no sabemos si vamos a poder conseguir las credenciales necesarias para hacer las peticiones, se adjunta aquí la forma de realizar las llamadas a dicha API.

Podemos obtener información con dos llamadas diferentes:

* ### Estación más próxima con plazas libres

Requiere los datos de Latitud y Longitud del dispositivo como parámetros para realizar la llamada.

`http://mapas.valencia.es/lanzadera/gps/valenbisi/libres/{lat}/{lon}`


* ### Estación más próxima con bicis disponibles

Requiere los mismos parámetros que la llamada anterior.

`http://mapas.valencia.es/lanzadera/gps/valenbisi/disponibles/{lat}/{lon}`


Si realizamos una petición de plazas disponibles en paradas de valenbisi cercanas a nuestra ubicación {"39473681","-369826"}

    http://mapas.valencia.es/lanzadera/gps/valenbisi/libres/39454219/-356711

*   Para solicitar las bicis disponibles solo habría que cambiar el parámetro "libres" de la petición por "disponibles".

    En ambos casos, lo que se obtiene es un fichero .xml con la información de cada estación que coincide en cada elemento del vector. Estos elementos tienen el siguiente formato:

    [
    {"latDestino":39473681, 
    "lonDestino":-369826, 
    "distancia":2438, 
    "titulo":"VALENBISI", 
    "mensaje":"GLORIETA - PAZ\nPlazas libres: 271"}
    ]