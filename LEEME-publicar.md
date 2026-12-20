# Academia PLC v2.5 · publicar en GitHub

App independiente con cuatro cursos: RSLogix 500 (78 lecciones), RSLogix 5000 (62), FactoryTalk View (52)
y el nuevo curso de Redes de comunicación industrial Rockwell (42). Total: 234 lecciones.
Funciona sin internet una vez instalada. Temas: Claro (predeterminado), Papel y Oscuro.

## Novedad de la v2.5: curso «Redes de comunicación industrial» (acento ámbar, marca NET)
8 módulos y 42 lecciones, orientado a Rockwell Automation:
1. Fundamentos de redes (5) · 2. EtherNet/IP y CIP (6) · 3. IP, switches y anillo DLR (6)
4. RSLinx y FactoryTalk Linx (5) · 5. DeviceNet y ControlNet (5) · 6. DF1, DH-485 y DH+ (5)
7. Mensajes entre PLC (5) · 8. Diagnóstico y ciberseguridad (5)

Cada lección trae teoría con figuras, vídeo, simulador, diagnóstico de caso, errores típicos y evaluación de 6 preguntas.

### Tres apariencias de esquemas y simulación
- Figuras de lección: vista isométrica de planta (equipos, cables, rótulos y «Error típico»).
- Simuladores de práctica: pantallas con el aspecto del software (RSLinx Classic, Studio 5000).
- Simuladores especiales: 
  · «Anillo DLR»: corta y restaura cables y observa cómo se recupera el anillo.
  · «MSG a un SLC 5/05»: cuadro Message Configuration con ruta y bits DN/ER.
  · «Detective de redes» (módulo 8): centro de control oscuro con ping, LED, IP y ARP para resolver tres casos.

### Contenido que conviene verificar con tus equipos
El curso se escribió a partir de conocimiento general de Rockwell. Nombres de menús y campos de RSLinx y
Studio 5000, números de conexiones, códigos de error de MSG y datos de módulos pueden variar con la versión
o el firmware: compáralos con tu software y la hoja de datos. Si encuentras diferencias, avísame y se corrigen.

## Se mantiene de versiones anteriores
- v2.4: lector de voz («Escuchar») en cada lección, con barra, velocidad, temporizador y pronunciación técnica.
  Usa las voces de tu teléfono; para oír sin internet instala los datos de voz en español (Ajustes › Texto a voz).
- v2.3: simuladores como ventanas de software y 7 con cuadros de diálogo reales.
- v2.2: RSLogix 5000 con teoría ampliada y recuadro ERROR TÍPICO.
- v2.1: símbolos reales de RSLogix 500 y Studio 5000 en los simuladores de escalera.

## Si ya tienes el repositorio `academia-plc` publicado
1. Abre el repositorio en GitHub > Add file > Upload files.
2. Sube index.html, sw.js y manifest.webmanifest y reemplaza los existentes.
   (Los tres icon-*.png ya están; solo vuelve a subirlos si los cambiaste.)
3. Espera un minuto a que Pages se actualice, abre la app en Chrome y recarga una vez.
   Si ves la versión anterior, borra los datos del sitio o reinstala el acceso directo.

## Si es la primera vez
Crea un repositorio nuevo, sube TODOS los archivos de esta carpeta,
activa Settings > Pages > Deploy from a branch > main > / (root) y abre el enlace en Chrome > Instalar app.

Tu avance y calificaciones se guardan en el propio dispositivo. Desde Calificaciones puedes
exportar un respaldo e importarlo en otro equipo.
