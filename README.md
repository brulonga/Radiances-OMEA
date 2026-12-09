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

## 1. Dependencias e instalación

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

## 2. Función para obtener las radiancias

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

## 3. Función para analizar los resultados

La segunda función más importante es la de ```plot_analysis```. Esta función lee el diccionario creado con los resultados de las miles de imagenes mencionadas anteriormente y genera diversos gráficos: un scatter plot con colormap por angulo de scattering de las radiancias de las cámaras normalizadas frente a las radiancias simuladas (```radiance_fit_norm()```), un scatter plot con colormap por angulo de scattering de las radiancias de las cámaras en cuentas digitales frente a las radiancias simuladas absolutas (```radiance_fit_absolute()```), un density plot con de las radiancias de las cámaras normalizadas frente a las radiancias simuladas (```density_plot()```), un density plot de las diferencias relativas en porcentage (calculadas con las radiancias normalizadas) frente a el angulo de scattering, el azimuth, el zenith, el SZA, el AOD, el field of view, el skyerror de la inversión utilizada para simular, la mediana de la temperatura de la cámara y la fecha (```angle_differences()```, ```sza_differences()```, ```aod_differences()```, ```fov_differences()```, ```sky_error_differences()```, ```temp_differences()```, ```datetime_differences()```), asi como un diagrama de dos angulos (azimuth, scat_angle) con colormap de las diferencias relativas.

Por las restricciones de github para archivos de más de 100 mb, el ```dict_completo_github.jsonl```, es una versión reducida del archivo original que cuenta con 2900 ejemplos frente a los 5700 del archivo original.

Los atributos de esta función son los siguientes:

```
jsonl_path = '../results/dict_completo.jsonl' # Esta función solo funciona con archivos jsonl
plane = 'both'                                # Opciones: almucantar | hybrid | both (almucantar e híbrido representados a al vez)
min_scattering = 0.0                          # Si para hacer el ajuste quiero filtrar por angulo de scattering minimo
max_sigma_rel = 0.05                          # Para filtrar los puntos por incertidumbre máxima tolerada.
max_sky_error = 5.0                           # Para filtrar los puntos por maximo sky error de la inversion de AERONET tolerado.
min_sza = 0.0                                 # Para filtrar los puntos por SZA mínimo.
max_aod = 1.5                                 # Para filtrar los puntos por aod máximo.
min_aod = 0.2                                 # Para filtrar los puntos por aod mínimo.
year = [2023, 2024, 2026]                     # Para filtrar los puntos por año.
```

Un ejemplo de uso se puede encontrar también en el cuaderno de jupyter.

#### 3.1 Obtención de las radiancias absolutas

Mediante la pendiente que nos da el ajuste de los puntos del: scatter plot con colormap por angulo de scattering de las radiancias de las cámaras en cuentas digitales frente a las radiancias simuladas absolutas, puedo obtener com pasar mis radiancas en cuentas digitales a radiancias en [$W \cdot m^{-2} \cdot sr^{-1} \cdot nm$].

Se pude lueog comparar como queda cuando aplicamos el coeficiente en otro scatter plot (```radiance_fit_calibrated()```) y en otro density plot (```density_plot_calibrated()```).

## 4. Medida de la incertidumbre con el año 2026 (fuera de la calibración)

Para ver realmente como de consistente es nuestra calibración, con uno de los años que no hemos usado para la calibración (2026) vemos como queda el histograma de deiferencias, relativas y absolutas.
Para ello, de llama a la función ```calculo_incertidumbre()``` que contiene los siguientes atributos:

```
jsonl_path = '../results/dict_completo.jsonl' # Esta función solo funciona con archivos jsonl
plane = 'both'                                # Opciones: almucantar | hybrid | both (almucantar e híbrido representados a al vez)
min_scattering = 0.0                          # Si para hacer el ajuste quiero filtrar por angulo de scattering minimo
max_sigma_rel = 0.05                          # Para filtrar los puntos por incertidumbre máxima tolerada.
max_sky_error = 5.0                           # Para filtrar los puntos por maximo sky error de la inversion de AERONET tolerado.
min_sza = 0.0                                 # Para filtrar los puntos por SZA mínimo.
max_aod = 1.5                                 # Para filtrar los puntos por aod máximo.
min_aod = 0.2                                 # Para filtrar los puntos por aod mínimo.
year = [2023, 2024, 2026]                     # Para filtrar los puntos por año.
factor_red = 11428558007.94859                # Coeficiente de calibración para radiancias absolutas en [$W \cdot m^{-2} \cdot sr^{-1} \cdot nm$] para el canal rojo
factor_green = 11939583716.080328             # Coeficiente de calibración para radiancias absolutas en [$W \cdot m^{-2} \cdot sr^{-1} \cdot nm$] para el canal verde
factor_blue = 10822515861.232399              # Coeficiente de calibración para radiancias absolutas en [$W \cdot m^{-2} \cdot sr^{-1} \cdot nm$] para el canal azul
relativa_bool = True                          # Es un flag boolenao para decir si se quiere representar el histograma de diferencias con las radiancias normalizadas (True) o absolutas (False)
```

La leyenda de los histogramas generados indica el número de puntos, la media, la mediana y la desviación estándar del conjunto de datos.

## 5. Comparación radiancias de AERONET

Se comparan las radiancias obtenidas por los fotómetros solares de AERONET en hýbrido y almucantar (guardadas en ```radiances_sunphotometer```) con las radiancias obtenidas con la cámara. Para ello se ha construido la función ```aeronet_radiances()``` que lee el fichero de radiancias de aeronet dependeindo del plano y para la fecha más cercana para cada longitud de onda más cercana obtiene las radiancias de ambas ramas. Luego impone el criterio de simetría con tolerancia del 20% y las guarda junto con los angulos correspondientes como (```aeronet_radiance``` y ```aeronet_angle```)

La función tiene los mismos atributos que la anterior prácticamente:

```
jsonl_path = '../results/dict_completo.jsonl' # Esta función solo funciona con archivos jsonl
plane = 'both'                                # Opciones: almucantar | hybrid | both (almucantar e híbrido representados a al vez)
min_scattering = 0.0                          # Si para hacer el ajuste quiero filtrar por angulo de scattering minimo
max_sigma_rel = 0.05                          # Para filtrar los puntos por incertidumbre máxima tolerada.
max_sky_error = 5.0                           # Para filtrar los puntos por maximo sky error de la inversion de AERONET tolerado.
min_sza = 0.0                                 # Para filtrar los puntos por SZA mínimo.
max_aod = 1.5                                 # Para filtrar los puntos por aod máximo.
min_aod = 0.2                                 # Para filtrar los puntos por aod mínimo.
year = [2023, 2024, 2026]                     # Para filtrar los puntos por año.
factor_red = 11428558007.94859                # Coeficiente de calibración para radiancias absolutas en [$W \cdot m^{-2} \cdot sr^{-1} \cdot nm$] para el canal rojo
factor_green = 11939583716.080328             # Coeficiente de calibración para radiancias absolutas en [$W \cdot m^{-2} \cdot sr^{-1} \cdot nm$] para el canal verde
factor_blue = 10822515861.232399              # Coeficiente de calibración para radiancias absolutas en [$W \cdot m^{-2} \cdot sr^{-1} \cdot nm$] para el canal azul
```

Y te puede generar el mismo analisis que el hecho previamente en la comparación contra las simuladas: ```radiance_fit_norm_aeronet()```, ```radiance_fit_absolute_aeronet()```, ```density_plot_aeronet()```, ```angle_differences()```, ```sza_differences()```, ```aod_differences()```, ```fov_differences()```, ```sky_error_differences()```, ```temp_differences()```, ```datetime_differences()```.

## 6. Organización del .jsonl

```
josnl = {
    "metadata": {
        "plane": str(),
        "fov_factor": float(),
        "offset": int(),
        "camera_dt": str(), 
        "simulation_dt": str(),
        "sza": float(),
        "sazi": float(),
        "elevation": float(),
        "latitude": float(),
        "longitude": float(),
        "temperature_min": float(),
        "temperature_max": float(),
        "temperature_median": float(),
        "bandwidth": int(),
        "aod_440": int(),
        "diff": int(),
        "sky_error": int(),
    },
    "camera_data": {
        "symetric": {
            "red": {
                "azimuth": [],
                "zenith": [],
                "scat_angle": [],
                "radiances": [],
                "sigma": [],
                "fov": [],
                "simulated": [],
                "absolute_simulated": [],
                "aeronet_radiance"": [],
                "aeronet_angle": []
            },
            "green": {
                "azimuth": [],
                "zenith": [],
                "scat_angle": [],
                "radiances": [],
                "sigma": [],
                "fov": [],
                "simulated": [],
                "absolute_simulated": [],
                "aeronet_radiance"": [],
                "aeronet_angle": []
            },
            "blue": {
                "azimuth": [],
                "zenith": [],
                "scat_angle": [],
                "radiances": [],
                "sigma": [],
                "fov": [],
                "simulated": [],
                "absolute_simulated": [],
                "aeronet_radiance"": [],
                "aeronet_angle": []
            }
        },
        "both_branch": {
            "red": {
                "azimuth": [],
                "zenith": [],
                "scat_angle": [],
                "radiances": [],
                "sigma": [],
                "simulated": [],
                "absolute_simulated": [],
                "aeronet_radiance"": []
            },
            "green": {
                "azimuth": [],
                "zenith": [],
                "scat_angle": [],
                "radiances": [],
                "sigma": [],
                "simulated": [],
                "absolute_simulated": [],
                "aeronet_radiance"": []
            },
            "blue": {
                "azimuth": [],
                "zenith": [],
                "scat_angle": [],
                "radiances": [],
                "sigma": [],
                "simulated": [],
                "absolute_simulated": [],
                "aeronet_radiance"": []
            }
        }  
    }
}
```

## 7. Organización del repositorio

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

Las radiancias de aeronet deben estar:

```
Radiancias-OMEA
  ├──radiances_sunphotometer/
      ├──20120101_20261231_Valladolid.alm     # Radiancias de AERONET tomadas con almucantar
      ├──20120101_20261231_Valladolid.hyb     # Radiancias de AERONET tomadas con híbrido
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
