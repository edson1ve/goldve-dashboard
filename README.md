# Especificación — GOLDVE Dashboard

## 1. Qué es

GOLDVE Dashboard es el panel de control del ecosistema GOLDVE, con su propia API REST: presenta los datos del sistema y del usuario, gestiona la preventa, y concentra en el navegador tres herramientas de operación Web3 — intercambio directo entre tokens (Direct Swap), un disyuntor de protección (Circuit Breaker) y un validador de contratos inteligentes. Resuelve la necesidad de una consola única desde la que consultar el estado del ecosistema y operar sobre sus contratos con salvaguardas.

## 2. Estado

Proyecto **rescatado, reparado y probado en 2026-11**: la API quedó funcional contra su base de datos en las pruebas del rescate — realizadas contra una base de datos con datos sembrados — tras corregir los defectos de la capa de acceso a datos y de codificación que impedían su funcionamiento. Las reparaciones y sus pruebas constan en el archivo interno del autor. Las credenciales de los archivos de configuración viajan como marcadores: se sustituyen por valores reales solo en el entorno de despliegue.

## 3. Arquitectura y componentes

- **Interfaz del panel:** páginas y contenido del dashboard que consume la API y los módulos de operación.
- **API REST:** conjunto de endpoints tras un enrutador — datos del sistema, datos del usuario, registro de compras de preventa, registro de conexiones y validación de intercambios.
- **Capa de acceso a datos:** conexión y consultas a la base de datos del ecosistema, compartida por todos los endpoints.
- **Direct Swap:** módulo de intercambio directo entre tokens, el componente de mayor tamaño del panel (cerca de dos mil líneas).
- **Circuit Breaker:** disyuntor que detiene la operación ante condiciones anómalas.
- **Validador de contratos inteligentes:** comprobación de contratos en el navegador antes de interactuar con ellos.
- **Gestores del panel:** variantes de la lógica del dashboard para los distintos modos de operación.
- **Capa de configuración:** configuración por entornos (local y producción) con las credenciales como marcadores.
- **Esquemas de base de datos:** estructura completa y datos semilla de ejemplo, sin datos de usuarios.

Flujo de datos: la interfaz consulta la API REST; los endpoints leen y escriben en la base de datos a través de la capa de acceso a datos; los módulos Web3 operan en el navegador contra los contratos del ecosistema, con el Circuit Breaker y el validador como salvaguardas previas.

## 4. Stack tecnológico

- **Lenguajes:** PHP, JavaScript, HTML y CSS; SQL para los esquemas.
- **Base de datos:** MySQL / MariaDB.
- **Web3:** interacción con contratos inteligentes en el navegador (billetera del visitante).
- **Configuración:** archivos de configuración por entorno y variables de entorno.

## 5. Capacidades demostradas

- API REST funcional y probada contra base de datos con datos sembrados.
- Consulta de datos del sistema y del panel personal del usuario.
- Registro de compras de preventa.
- Intercambio directo de tokens con disyuntor de protección integrado.
- Validación de contratos inteligentes en el navegador.
- Esquemas de base de datos reproducibles: estructura y datos semilla sin información de usuarios.

## 6. Custodia del código

El código fuente de este proyecto permanece en custodia interna del autor, por contener la historia operativa del sistema. Esta especificación es el registro público del trabajo realizado. El código está disponible para revisión técnica en un contexto profesional, bajo acuerdo entre las partes.

## 7. Créditos y licencia

Desarrollado por Edson Manuel Solorzano Belisario · CriptoInversiones
Autor: https://criptoinversiones.net
Donaciones: https://paypal.me/Edson1usd
Billetera de desarrollador verificada (BABT · BNB Chain): 0x1C59F50EF273f4C940Fd184097C19aDE92433F49

El código de este proyecto se licencia bajo GPLv3 o posterior, conforme al estándar de la casa. Esta especificación se publica bajo los mismos términos de atribución: puede citarse, enlazarse y reproducirse reconociendo la autoría de Edson Manuel Solorzano Belisario · CriptoInversiones.
