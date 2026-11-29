# Hola, soy Santino Zarate 👋

Estudiante de **Ingeniería Informática** en Argentina. Me gusta construir productos que usa gente real y venderlos cara a cara.

---

## 🏋️ +Rep: la app de los gimnasios

**[plusrep.com.ar](https://plusrep.com.ar)** · En producción, con gimnasios que la usan todos los días.

Una app instalable (PWA) que reemplaza la rutina en papel o por WhatsApp:

- **El profe** arma rutinas en segundos (con plantillas), sigue a cada alumno semana a semana y responde pedidos de cambio.
- **El alumno** entrena con el celu: anota series y kilos aunque no haya señal, ve la técnica animada de cada ejercicio y su progreso (racha, récords, logros, ranking del mes).
- **El dueño** ve todo el gimnasio: retención, quién está dejando de venir, cuotas, asistencia con QR y un resumen por mail cada mes.
- Versiones con la marca de cada gimnasio, a partir del mismo código.

<p>
  <img src="img/alumno.png" width="230" alt="Inicio del alumno">
  &nbsp;
  <img src="img/racha.png" width="230" alt="Progreso y racha semanal">
  &nbsp;
  <img src="img/profe.png" width="230" alt="Panel del profe">
</p>

**Cómo está hecha**

| Parte | Tecnología |
| --- | --- |
| App | React · TypeScript · Vite · PWA (funciona sin conexión) |
| Backend | Supabase: PostgreSQL, Auth, Edge Functions, cron |
| Hosting | Cloudflare Pages |
| Avisos | Web Push · mails automáticos |

**Seguridad:** permisos por fila en la base de datos (RLS) en cada tabla, ningún secreto en la app y 75 pruebas automáticas que intentan acceder a datos ajenos y tienen que fallar.

> El código es privado porque es un producto comercial. Lo desarrollé con asistencia de IA (Claude Code), y yo tomé las decisiones de producto, diseño y seguridad.

---

## 📚 Aprendiendo ahora

API de Claude · MCP (Model Context Protocol) · agentes de IA para pequeñas empresas

## 📫 Contacto

✉️ zaratesantino1@gmail.com
