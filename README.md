# Sistema de Gestión Agropecuaria HUMUS

HUMUS es un sistema integral de monitoreo para fincas, diseñado para supervisar cultivos, ganado y condiciones ambientales. El sistema mide parámetros como:

- Temperatura ambiental
- Presión atmosférica
- Humedad del suelo
- Salinidad
- Humedad del aire

Los datos se almacenan localmente y se pueden consultar mediante una aplicación móvil, sin necesidad de internet ni señal celular.

---

## Comenzando

Estas instrucciones te permitirán obtener una copia del proyecto en funcionamiento en tu máquina local para desarrollo y pruebas.

Consulta la sección de **Deployment** para conocer cómo desplegar la app en un dispositivo Android.

---

## Requerimientos previos

Antes de ejecutar la app, asegúrate de tener:

- Android Studio 2023.1 o superior
- Kotlin 1.8 o superior
- Java Development Kit (JDK) instalado
- Un dispositivo Android físico o un emulador

## Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/jonathan2814sak-commits/HUMUS.git
2. Abre Android Studio y selecciona Open an existing project, luego elige la carpeta del proyecto.

3. Espera a que Gradle sincronice las dependencias.

4. Conecta tu dispositivo o inicia un emulador Android.

5. Ejecuta la app presionando Run o el botón de Play en Android Studio.
   
## Demo de la aplicación

1. Al abrir la app, aparecerá una **pantalla de carga** con el logo oficial.
2. Luego, se mostrará la **pantalla de inicio de sesión o registro**, según si el usuario ya tiene cuenta.
3. Una vez dentro, se accederá a la **página principal** con diferentes herramientas de gestión y tableros de información.
4. Desde la página principal, los usuarios pueden navegar a los módulos de:
   - **Cosecha**
   - **Postcosecha**
   - **Tipos de cultivos**
   - **Condiciones ambientales**
   - **Calidad del terreno**
5. Además, podrán **configurar parámetros** y **consultar datos históricos**.

## Estructura principal del sistema

HUMUS se organiza en varios módulos clave:

- **Módulo de Cosecha**: Permite registrar y supervisar la siembra y recolección de cultivos.
- **Módulo de Postcosecha**: Controla almacenamiento, calidad y manejo posterior de los cultivos.
- **Tipos de Cultivos**: Gestiona información sobre diferentes cultivos disponibles en la finca.
- **Condiciones Ambientales**: Mide y registra parámetros como humedad, temperatura y salinidad del suelo.
- **Calidad del Terreno**: Evalúa factores que afectan la productividad y salud de la finca.

## Método de ejecución

La aplicación funciona de manera local, priorizando bajo consumo de energía y eficiencia. Los sensores envían datos a un gateway que los almacena en una tarjeta SD. La app permite:

- Consultar **datos históricos** hasta por un año.
- Descargar información mediante **Wi-Fi o Bluetooth** al dispositivo del usuario.
- Visualizar **estadísticas y gráficos** sencillos para la toma de decisiones.

---

## Deployment

Para desplegar la app en un dispositivo Android:

1. Asegúrate de que tu dispositivo tenga habilitada la **Depuración USB**.
2. Conecta el dispositivo a tu computadora.
3. Selecciona el dispositivo en **Android Studio**.
4. Presiona **Run** para instalar y ejecutar la app en el dispositivo.

## Equipo de desarrollo

- **Jonathan** – Coordinación técnica y programación  
- **Jensell (Furcio)** – Programación y desarrollo  
- **Cindy** – Diseño gráfico e interfaz  
- **Aviuth** – Comunicación  
- **Augusto** – Marketing
