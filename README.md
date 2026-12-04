# Plataforma de Gestión y Seguimiento Judicial · S&C Consulting

Portal web para que una firma de abogados registre sus procesos judiciales, detecte actuaciones nuevas, controle los términos en días hábiles y prepare mensajes a sus clientes con aprobación del abogado.

**🔗 Demo en línea:** https://juanita0618.github.io/portal-judicial-syc/

| Cuenta de prueba | Correo | Contraseña |
|---|---|---|
| Abogada | andrea.rincon@syc.com.co | Demo2026* |
| Administrador | camilo.perez@syc.com.co | Demo2026* |

La pantalla de inicio tiene botones que llenan estos datos.

![Tablero de la abogada](docs/tablero-abogada.png)

## Origen del proyecto

Empezó como proyecto de curso de **Ingeniería de Software II (Universidad Icesi, 2026-2)**. Levantamos los requisitos con el cliente y produjimos el SRS (27 requisitos funcionales y 16 no funcionales), el análisis PESTLE, las historias de usuario, los casos de uso, 235 casos de prueba funcionales y un prototipo navegable de 11 pantallas, además de una automatización para un agente de chat virtual en el portal.

Después implementé el SRS como una aplicación web funcional, con apoyo de IA para escribir el código.

**Mi rol en el equipo:**
- Participé en el diseño del prototipo y en sus ajustes después de las revisiones.
- Apoyé la definición de los requerimientos del sistema.
- Escribí las historias de usuario HU-05 a HU-08 (importación de procesos desde Excel, monitoreo de actuaciones, detalle del proceso y documentos judiciales).
- Participé en los diagramas de casos de uso.
- Estuve a cargo del módulo de alertas y términos procesales: los avisos al abogado, el cálculo de vencimientos en días hábiles y los recordatorios, que en esta versión funcionan de verdad.

## Qué hace

**Usuarios y acceso (S01)**
- Inicio de sesión por rol. El abogado solo ve sus procesos, incluso si intenta entrar por un enlace directo.
- Contraseñas guardadas como hash SHA-256.
- El administrador crea cuentas (solo con correos del dominio de la firma) y desactiva cuentas, para lo cual exige reasignar los procesos del abogado.

**Procesos y tableros (S02)**
- Registro con radicado de 23 dígitos. La aplicación lee la estructura oficial del número (municipio DANE, corporación, especialidad, despacho y año) para armar la cabecera, rechaza los duplicados y distingue un radicado inexistente de una consulta fallida.
- Importación masiva desde Excel, con un reporte de las filas rechazadas y su motivo.
- Portafolio con filtros combinados (cliente, estado, ciudad, área y situación del término), contador «N de M» y exportación a Excel.
- Tablero de la firma con la carga de cada abogado y un botón para avisar los pendientes vencidos.

**Monitoreo y documentos (S03)**
- Ciclo de monitoreo automático: consulta los procesos en seguimiento, detecta actuaciones nuevas sin duplicarlas, las marca como «Nueva» para el abogado responsable, vuelve a buscar los documentos que aún no se habían publicado y registra las consultas fallidas, que se pueden reintentar.
- Documentos propios del expediente (PDF, Word, Excel, JPG y PNG), con la opción «Solo interno».
- Configuración de la frecuencia de monitoreo y de la anticipación de los recordatorios (1 a 15 días hábiles), y auditoría de los cambios.

**Términos y notificaciones (S04)**
- Cálculo de vencimientos en días hábiles, sin fines de semana, festivos de Colombia 2026–2027 ni vacancia judicial.
- Al agregar una suspensión al calendario judicial, los términos afectados se recalculan y se avisa al abogado.
- Pendientes con estados «Vencido», «Vence hoy», «Vence mañana» y «Faltan N días hábiles».
- Avisos por correo y WhatsApp para actuaciones nuevas, términos por vencer y vencimientos del día.

**Clientes y mensajes (S05)**
- Contactos de empresas con registro de la autorización de contacto (Ley 1581 de 2012).
- Borradores automáticos para el cliente cuando hay novedades, como máximo uno por proceso y por ciclo. Nada se envía sin que el abogado lo apruebe.
- Edición, envío o descarte de cada borrador. Los adjuntos «Solo interno» no se pueden enviar, y cada envío queda en el historial.
- Base de conocimiento: el glosario activo es el contexto que usa la IA.
- En la versión conectada a Claude, la IA resume actuaciones (máximo 5 viñetas, solo con la fuente, marcado como contenido generado con IA) y propone otra redacción para los mensajes.

## Qué está simulado

Para respetar el requisito RNF-05 (no consultar servicios judiciales sin acceso autorizado), esta versión **simula** la consulta a la Rama Judicial, el envío de correos y el de WhatsApp. Todos los nombres, empresas y radicados son ficticios.

Los datos se guardan en el navegador de cada persona (`localStorage`), así que cada visitante tiene su propia copia de la demo. El botón «Restablecer datos de ejemplo» vuelve al estado inicial.

## Tecnologías

- HTML, CSS y JavaScript sin frameworks, en una sola página con enrutamiento por hash.
- [SheetJS](https://sheetjs.com/) para importar y exportar Excel.
- Web Crypto API para el hash de las contraseñas.
- Diseño basado en el prototipo aprobado: IBM Plex Sans, Newsreader y modo claro y oscuro. Funciona en celular.

## Cómo correrlo

No necesita instalación: abre `index.html` en el navegador o publícalo con GitHub Pages.

## Capturas

| | |
|---|---|
| ![Detalle del proceso](docs/detalle-proceso.png) | ![Mensajes al cliente](docs/mensajes-cliente.png) |
| ![Tablero de la firma](docs/tablero-firma.png) | ![Inicio de sesión](docs/inicio-sesion.png) |
