## Uso de recursos en la Mac

Priorizá un uso eficiente de CPU y RAM sin comprometer la calidad del trabajo.

- Al terminar o cancelar una tarea, cerrá los navegadores, instancias de Chromium, sesiones de Playwright y pestañas temporales que hayas abierto para esa tarea, salvo que el usuario necesite que queden abiertas.
- Detené los servidores locales, scripts, watchers y demás procesos temporales que hayas iniciado cuando ya no hagan falta. No dejes procesos en segundo plano sin una razón concreta.
- Antes de iniciar un servicio, verificá si ya hay una instancia adecuada disponible. Evitá levantar duplicados.
- Acotá las búsquedas al proyecto y a los archivos relevantes. Evitá escaneos recursivos innecesarios de toda la Mac y excluí dependencias, cachés y carpetas de compilación cuando no aporten a la tarea.
- Ejecutá de a una las tareas locales que consuman mucha CPU o RAM (por ejemplo, compilaciones, pruebas pesadas, renderizados o automatización de navegador), salvo que el paralelismo esté justificado. Si detectás uso alto sostenido, pausá o reducí el trabajo que iniciaste.
- Antes de finalizar, verificá que no queden procesos residuales que hayas iniciado. Identificalos por su sesión o PID; no cierres aplicaciones, pestañas ni procesos que ya estaban abiertos, que inició el usuario o cuyo origen no puedas confirmar. No uses cierres masivos por nombre.
- Si necesitás dejar algo activo, informale al usuario qué queda corriendo, por qué y cómo detenerlo.

## Resumen de cambios pedidos por clientes

Cuando termines cambios solicitados por un cliente mediante audios o imágenes enviados por el usuario, cerrá la respuesta con una lista breve en español de los cambios realizados. Usá un punto corto por cambio concreto. Si quedó algo pendiente o no se pudo realizar, indicálo en la lista.
