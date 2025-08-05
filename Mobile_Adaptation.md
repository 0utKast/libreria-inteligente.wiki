# Adaptación para Dispositivos Móviles

"Mi Librería Inteligente" ha sido optimizada para ofrecer una experiencia de usuario fluida y consistente en una amplia gama de dispositivos, incluyendo ordenadores de escritorio, tablets y teléfonos móviles. Esto se ha logrado mediante la implementación de un diseño responsivo en el frontend y ajustes en la configuración del backend para permitir el acceso desde redes externas.

## Cambios en el Frontend

La interfaz de usuario de la aplicación React ha sido adaptada para ajustarse dinámicamente a diferentes tamaños de pantalla. Las principales modificaciones incluyen:

*   **Menú de Navegación:** En pantallas pequeñas, el menú de navegación principal se transforma en un "menú hamburguesa" (`☰`) para optimizar el espacio y mejorar la usabilidad táctil.
*   **Ajustes de Diseño:** Se han realizado modificaciones en el CSS de varios componentes (como `Header.css`, `CategoriesView.css`, `LibraryView.css`, etc.) para asegurar que los elementos se redimensionen y reorganicen adecuadamente en dispositivos móviles, manteniendo la legibilidad y la funcionalidad.
*   **Gestión de URLs de API:** Se ha introducido un archivo `frontend/src/config.js` para centralizar la configuración de la URL del backend, facilitando la adaptación entre entornos de desarrollo local (`localhost`) y acceso remoto (IP local).

## Configuración del Backend para Acceso Remoto

Para que la aplicación sea accesible desde dispositivos móviles en la misma red local, el servidor backend de FastAPI debe iniciarse de una manera específica que permita conexiones desde cualquier dirección IP.

*   **Modificación en `start.bat`:** El script de inicio del backend (`start.bat`) ha sido actualizado para incluir el parámetro `--host 0.0.0.0` al comando `uvicorn`. Esto indica al servidor que escuche en todas las interfaces de red disponibles, no solo en `localhost`.

    ```bash
    uvicorn main:app --reload --port 8001 --host 0.0.0.0
    ```

## Cómo Acceder desde un Dispositivo Móvil

Una vez que el backend y el frontend estén ejecutándose en tu ordenador de escritorio, puedes acceder a la aplicación desde tu dispositivo móvil (teléfono o tablet) siguiendo estos pasos:

1.  **Asegúrate de que ambos dispositivos estén en la misma red Wi-Fi.**
2.  **Obtén la dirección IP local de tu ordenador de escritorio.** Puedes encontrarla abriendo una terminal y ejecutando:
    *   En Windows: `ipconfig` (busca la dirección IPv4 de tu adaptador Wi-Fi).
    *   En macOS/Linux: `ifconfig` o `ip a` (busca la dirección IP de tu interfaz de red activa, por ejemplo, `wlan0` o `en0`).
3.  **En el navegador de tu dispositivo móvil, introduce la siguiente URL:**

    ```
    http://<TU_IP_LOCAL>:3000
    ```
    Reemplaza `<TU_IP_LOCAL>` con la dirección IP que obtuviste en el paso anterior (por ejemplo, `http://192.168.1.100:3000`).

Esto te permitirá interactuar con "Mi Librería Inteligente" directamente desde tu dispositivo móvil, aprovechando el diseño responsivo y todas sus funcionalidades.
