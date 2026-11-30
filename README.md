# NEXA AI · Centro de Control

Aplicación web progresiva (PWA) para dar seguimiento al plan de trabajo del proyecto NEXA AI.

## Funciones
- Cronograma de 25 jornadas y cinco entregables.
- Registro de horas, resultados verificables, bloqueos y siguiente paso.
- Panel de progreso, insignias y bitácora.
- Exportación e importación de respaldos JSON.
- Diseño adaptable a escritorio y móvil.
- Caché de recursos para abrir la aplicación sin conexión después de la primera visita.

## Publicación con GitHub Pages
1. Abre Settings del repositorio.
2. Entra en Pages.
3. En Build and deployment, selecciona Deploy from a branch.
4. Elige la rama main y la carpeta /(root); guarda los cambios.
5. Espera a que GitHub Pages publique el sitio. La dirección esperada será:
   https://calinny17.github.io/nexa-ai-control-center/

## Privacidad y almacenamiento
Los registros se guardan en el almacenamiento local del navegador del dispositivo (`localStorage`). Publicar la PWA no sincroniza automáticamente los datos entre iPhone y Windows. Usa Respaldo y Restaurar para transferirlos manualmente. No se incluyen claves API ni datos personales en este repositorio.

## Actualizaciones
Cuando se publiquen cambios, el service worker actualizará su caché al volver a visitar la aplicación. Si un dispositivo conserva una versión anterior, cierra y vuelve a abrir la PWA tras unos instantes.
