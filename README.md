# MZ Launcher

[MZ Studio](https://studio.mitzustudios.com) · Windows x64 · Rust e iced · En desarrollo

MZ Launcher es un proyecto independiente para Minecraft Java Edition. Permite mantener partidas con distintas versiones del juego, cargadores, mundos y mods en instancias separadas. El jugador puede iniciar sesión con Microsoft, seleccionar Java automáticamente y compartir modpacks privados con su equipo mediante MZ Studio.

![Biblioteca de instancias de MZ Launcher](biblioteca.png)

## Integración prevista con CurseForge

Estamos solicitando acceso a la API para que los jugadores puedan buscar proyectos compatibles con su versión y cargador, consultar al autor y abrir la ficha original. El núcleo incluye una implementación para importar modpacks con manifest.json. Quedan pendientes las pruebas con la API real y la integración en la interfaz.

1. El jugador elige un proyecto o importa un modpack.
2. El launcher consulta la API oficial para identificar los archivos compatibles y comprobar los permisos de distribución.
3. Solo se automatizarán descargas autorizadas mediante la URL proporcionada por la API. Cuando falte el permiso o la URL, se dirigirá al jugador a la página oficial del archivo para su descarga manual.
4. El importador comprueba el SHA-1 de la descarga manual antes de incorporarla a la instancia. Si no coincide, el archivo queda pendiente.

No se reconstruirán enlaces de descarga ni se alojarán copias de archivos de CurseForge en nuestros servidores. La primera prueba será con un grupo reducido de jugadores.

## Explorador actual

Esta captura muestra el catálogo de Modrinth. El acceso a CurseForge sigue pendiente de aprobación.

![Explorador de Modrinth en MZ Launcher](explorar.png)

Este repositorio contiene la presentación pública del proyecto. Puedes comunicar incidencias en [Issues](https://github.com/Mitzunie/MZ-Launcher-CurseForge/issues) sin incluir credenciales, códigos de invitación ni datos personales.

Proyecto independiente de Mitzu Studios. Sin afiliación oficial con Mojang, Microsoft, Overwolf o CurseForge.
