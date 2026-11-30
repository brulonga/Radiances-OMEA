# Radiancias OMEA

<div align="center">

<a href="https://goa.uva.es/" target="_blank">
  <img src="assets/logo_goa.png" alt="GOA Logo" height="60">
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://ladis.uva.es/" target="_blank">
  <img src="assets/logo_ladis.png" alt="LADIS Logo" height="60">
</a>

<br>

**Bruno Longarela** | bruno.longarela@uva.es | bruno@goa.uva.es  
*Universidad de Valladolid | Group of Atmospheric Optics | Laboratory for Disruptive Interdisciplinary Science*

<br>

[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--7323--462X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-7323-462X)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4?logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=FJAiBj4AAAAJ&hl=en)

</div>

Código para obtener las radiancias relativas de las cámaras OMEA-3C y OMEA-3C-TF, además de simular dichas radiancias para los angulos correspondientes con GRASP mediante las inversiones de AERONET más cercanas y graficar los resultados.

El repositorio cuenta con 3 cuadernos de jupyter.

1. ```funcion_coeficientes_final.ipynb``` y ```funcion_dark_current_final.ipynb``` que presentan un analisis previo sobre los coeficientes lineales y como sacar el readout noise.

2. ```funcion_radiancias_final.ipynb``` este archivo presenta la mayor parte del codigo del repositorio y se explica en detalle más adelante.

## Dependencias e instalación

```
# git clone this repository
git clone 
cd Radiances-OMEA

# create python environment
python3 -m venv venv_radiances
source venv_radiances/bin/activate

# install python dependencies
pip install -r requirements.txt
```

## Función para obtener las radiancias

En ```funcion_radiancias_final.ipynb``` encontraremos una la función principal llamada ```obtener_radiancias```, con los siguientes atributos:

Esta función saca las radiancas para un plano de los guardados en el archivo .h5 reducido y te devuelve la radiancia, con su error, con su angulo de scattering, azimutal y cenital. Además te guarda el resultado en un archivo y te simula las radiancias para ese mismo ejemplo (las cuales se guardan también). Además, te puede graficar las radiancias en función del angulo que elijas, así como las simuladas, hacer el ajuste entre las radiancias de la cámara normalizadas y las radiancias simuladas normalizadas y el ajuste entre las radiancias de la camara en cuentas digitales y las radiancias simuladas absolutas.

En principio no esta adaptado para simular el zenith ni el plano principal pero es fácilmente adaptable.

```
file = '../reduced_h5/almucantar/C013_20230704_1710_reduced.h5' # Path del archivo h5 que queremos procesar
camera_id = 'C013'                                              # Cámara a la que pertenece (sirve para diferenciar con y sin filtro tribanda)
plane = 'almucantar'                                            # Opciones: almucantar | hybrid | principal_plane | zenith
inversion_file = '20120101_20261231_Valladolid.all'             # Si vamos a simular, de aquí cogemos los datos de los aerosoles. Se busca en la ruta
                                                                # f'../inversions/{plane}/{inversion_file}'. Debemos colocar ahí el .all
source = 'jsonl'                                                # Se acepta el jsonl y el txt. El jsonl guarda metadatos, las dos ramas y el filtrado por
                                                                # puntos simétricos. El txt solo guarda las dos ramas.
output_file = '../results/prueba'                               # output donde se genera el archivo prueba.txt o prueba.jsonl
plot = True                                                     # si además de genrear el archivo quiero ver por pantalla los resultados
symetric = True                                                 # si es tipo jsonl. Puede elegir ver los resultados para las dos ramas o para una.
both = False                                                    # Por ejemplo aquí le digo que no quiero ver los dos, solo la ya filtrada por simetria
which_angle = 'scat_angle'                                      # En función de que angulo quiero graficar (scat_angle | azimuth | zenith)
simulate = True                                                 # Si quiero simular para comparar los resultados y guardarlos en el jsonl o en el txt
min_scattering = 0.0                                            # Si para hacer el ajuste quiero filtrar por angulo de scattering minimo
max_sigma_rel = 0.05                                            # Para filtrar los puntos por incertidumbre máxima tolerada.
```

Un ejemplo de uso de esta función viene en el propio cuaderno junto con dos .h5 de prueba. Uno sale muy bien y otro sale regular.

Además se muestra el potencial de esta función mediante otro ejemplo en el que se analizan mas de 5000 imágenes guardando todos los resultados en un .jsonl el cual también se proporciona en este repositorio en ```results/```.

Si un ejemplo ya se ha procesado no se vuelve a procesar si no que se lee del archivo donde se ha guardado. Si un ejemplo se ha procesado epro no se ha simulado, solo se simula y se guardan la simulación. De esta forma tienes una entrada diferenciada por fecha y por plano (almucantar, hybrid,...)

## Función para analizar los resultados

La segunda función más importante es la de ```plot_analysis```. Esta función lee el diccionario creado con los resultados de las miles de imagenes mencionadas anteriormente y genera diversos gráficos: un scatter plot con colormap por angulo de scattering de las radiancias de las cámaras normalizadas frente a las radiancias simuladas, un scatter plot con colormap por angulo de scattering de las radiancias de las cámaras en cuentas digitales frente a las radiancias simuladas absolutas, un density plot con de las radiancias de las cámaras normalizadas frente a las radiancias simuladas, un density plot de las diferencias relativas en porcentage (calculadas con las radiancias normalizadas) frente a el angulo de scattering, el azimuth, el zenith, el SZA, el AOD, el field of view, el skyerror de la inversión utilizada para simular, la mediana de la temperatura de la cámara y la fecha, asi como un diagrama de dos angulos (azimuth, scat_angle) con colormap de las diferencias relativas.

Por las restricciones de github para archivos de más de 100 mb, el ```dict_completo_github.jsonl```, es una versión reducida del archivo original que cuenta con 2900 ejemplos frente a los 5700 del archivo original.

Los atributos de esta función son los siguientes:

```
jsonl_path = '../results/dict_completo.jsonl' # Esta función solo funciona con archivos jsonl
plane = 'both'                                # Opciones: almucantar | hybrid | both (almucantar e híbrido representados a al vez)
min_scattering = 0.0                          # Si para hacer el ajuste quiero filtrar por angulo de scattering minimo
max_sigma_rel = 0.05                          # Para filtrar los puntos por incertidumbre máxima tolerada.
max_sky_error=5.0                             # Para filtrar los puntos por maximo sky error de la inversion de AERONET tolerado.
min_sza=0.0                                   # Para filtrar los puntos por SZA mínimo.
max_aod = 1.5                                 # Para filtrar los puntos por aod máximo.
min_aod = 0.2                                 # Para filtrar los puntos por aod mínimo.
```

Un ejemplo de uso se puede encontrar también en el cuaderno de jupyter.

## Organización del repositorio

Las inversiones deben estar en:

```
Radiancias-OMEA
  ├──inversions/
      ├──almucantar/ # Inversiones de AERONET hechas con almucantar
      ├──hybrid/     # Inverisones de AERONET hechas con híbrido
```

Los archivos h5 reducidos:

```
Radiancias-OMEA
  ├──reduced_h5/
      ├──almucantar/
      ├──hybrid/
      ├──prueba_github/ # archivos de prueba para subir a github     
```

Las simulaciones además nos generan ciertos archivos de output:

```
Radiancias-OMEA
  ├──output/
      ├──almucantar/ # Output de las simulaciones de almucantar (depende de si usaste las inverisones de almucantar o de híbrido)
      ├──hybrid/     # Output de las simulaciones de hybrid
```

```
Radiancias-OMEA
  ├──sdata/
      ├──almucantar/ # Sdata de las simulaciones de almucantar
      ├──hybrid/     # Sdata de las simulaciones de hybrid
```

En utils, tenemos la climatologia y el espectro extraterrestre y en settings los archivos de settings que usamos para lanzar las simulaciones. ```sunphotometer.yml``` actúa como archivo base y el ```sunphotometer_modificado.yml``` es el archivo que va almacenando los datos de cada ejemplo y con el que se lanza la simulación.
