# Namer App: Generador de Nombres Aleatorios 🚀

Este proyecto es una aplicación Flutter desarrollada como parte de un codelab introductorio. Su propósito es generar pares de palabras aleatorias y permitir la gestión de favoritos, implementando una arquitectura básica de navegación y estado.

## Características

-   **Generación de Palabras:** Genera pares de palabras aleatorias utilizando la librería `english_words`.
-   **Gestión de Estado Centralizada:** Utiliza el paquete `provider` para manejar el estado de la aplicación, incluyendo el par de palabras actual (`current`) y la lista de favoritos (`favorites`).
-   **Favoritos Funcionales:** Permite a los usuarios marcar y desmarcar pares de palabras.
-   **Navegación:** Implementa un `NavigationRail` para la navegación entre dos vistas:
    1.  **Home:** Generador de palabras.
    2.  **Favorites:** Muestra los pares de palabras guardados por el usuario.
-   **Diseño Moderno:** Implementación de la temática **Material 3** y uso de *widgets* como `BigCard` para un diseño limpio y adaptable.

## Estructura del Proyecto

El código fuente principal se encuentra en `lib/main.dart` y se divide en:

-   `MyAppState`: Lógica de negocio (estado).
-   `MyHomePage`: Contenedor principal con la lógica de navegación (`NavigationRail`).
-   `GeneratorPage`: Interfaz para generar palabras.
-   `FavoritesPage`: Interfaz para listar los favoritos.

## Requisitos y Ejecución

Para ejecutar esta aplicación, necesitas tener instalado:

-   **Flutter SDK**
-   **Dart SDK**

1.  Abre la terminal en la carpeta principal del proyecto.
2.  Ejecuta `flutter pub get` para obtener las dependencias (`provider` y `english_words`).
3.  Ejecuta `flutter run` para iniciar la aplicación en un emulador o dispositivo físico.