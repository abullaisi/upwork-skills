<p align="center"><img src="assets/social-preview.png" alt="upwork-skills: 5 free agent skills for Upwork freelancers" width="100%"></p>

# upwork-skills

<p align="center"><a href="README.md">English</a> · <a href="README.id.md">Bahasa Indonesia</a> · <strong>Español</strong></p>

**Habilidades de agente de IA para freelancers de Upwork, extraídas de un playbook real de un perfil Top Rated Plus.**

1.3K instalaciones en [skills.sh](https://skills.sh/abullaisi/upwork-skills) a diciembre de 2026.

*Proyecto comunitario. No está afiliado ni respaldado por Upwork.*

Cinco habilidades que convierten a Claude, Cursor, Codex o cualquier agente compatible con SKILL.md en un operador freelance funcional: uno que califica empleos antes de que gastes Connects, redacta propuestas que vencen la inundación de IA, responde invitaciones rápido, audita tu perfil y maneja las conversaciones difíciles con los clientes.

Cada habilidad se construye a partir de dos fuentes: la guía publicada por el propio Upwork (citada dentro de cada habilidad) y el playbook real y documentado de un freelancer Top Rated Plus (top 3%). Cuando el consejo oficial y los resultados en el campo discrepan, las habilidades lo indican y te dicen cuál gana. Sin personificaciones de rol, sin estadísticas inventadas.

## Las habilidades

| Habilidad | Qué hace | Cuándo usarlo |
|---|---|---|
| [upwork-job-qualifier](upwork-job-qualifier/SKILL.md) | Veredicto sobre una publicación de empleo: postular, omitir o proceder con precaución. Análisis del historial del cliente, señales de alerta, economía de los Connects. | "¿Vale la pena gastar mis Connects en este empleo?" |
| [upwork-proposal-writer](upwork-proposal-writer/SKILL.md) | Redacta propuestas con el método de cinco pasos; revisa borradores existentes. | "Escribe una propuesta para este empleo" |
| [upwork-invitation-responder](upwork-invitation-responder/SKILL.md) | Aceptar, rechazar o rechazar-y-referir una Invitación a Entrevista. | "Un cliente me invitó, ayúdame a responder" |
| [upwork-profile-optimizer](upwork-profile-optimizer/SKILL.md) | Auditoría de perfil con puntuación, correcciones prioritarias, incluyendo la capa de búsqueda por IA (AEO). | "¿Por qué no recibo invitaciones?" |
| [upwork-client-messenger](upwork-client-messenger/SKILL.md) | Mensajes a mitad de contrato: retrasos, ampliación del alcance, aumentos de tarifa, finalización de contratos, solicitud de reseñas. | "El cliente sigue agregando alcance" |

Juntas cubren todo el ciclo: elegir bien, ser elegido, ser encontrable y gestionar la relación.

## Instalación

Con el [skills CLI](https://skills.sh):

```bash
npx skills add abullaisi/upwork-skills --all
```

O manualmente: copia cualquier carpeta de habilidad en el directorio de habilidades de tu agente (`.claude/skills/` para Claude Code, `.agents/skills/` para Codex) y se cargará en la siguiente sesión.

## El atajo del perfil

Cada habilidad lee un `upwork-profile.md` opcional desde tu directorio de trabajo o `~/.claude/`: tu línea de identidad, nicho, enlaces del portafolio y tarifa. Guárdalo una vez y las habilidades dejarán de preguntar. Ejemplo:

```markdown
# Mi perfil freelance
- Rol: Diseñador UI/UX, 5+ años, dashboards SaaS
- Tarifa: tu tarifa por hora
- Portafolio: 3-5 enlaces que realmente envías a los clientes
```

## ¿Por qué estas en lugar de solo pedirle a una IA

La IA integrada de Upwork redacta propuestas para todos los freelancers de la plataforma, de forma gratuita. Ese es el problema: la salida genérica de IA ahora es el estándar que los clientes omiten al desplazarse. Estas habilidades codifican las partes que una herramienta de la plataforma no puede o no hará: juicio sobre qué empleos omitir (las plataformas lucran cuando postulas más, no menos), un método de propuesta con correcciones de campo que ganaron contratos reales, y movimientos de conversación con clientes probados en hilos reales. Las fuentes se citan en cada archivo, así que puedes verificarlas tú mismo.

## Contribuciones

Las contribuciones son bienvenidas, y las pequeñas cuentan:

- **Correcciones**: guías que han caducado, un mecanismo que cambió.
- **Traducciones**: cualquier habilidad, cualquier idioma. Las versiones en Bahasa Indonesia son un objetivo de primera categoría.
- **Nuevas habilidades**: más técnicas de Upwork (precios, preparación del portafolio, flujos de trabajo de nicho) encajan aquí. Otras plataformas merecen su propio paquete. Abre un issue primero para acordar el alcance.

Mantén las reglas de la casa: tono humano natural, sin estadísticas inventadas, fuentes citadas, sin nombres de clientes ni tarifas reales en los ejemplos, y sin scraping o automatización que viole los términos de cualquier plataforma.

## Vigencia

**Guía verificada hasta julio de 2026.** Upwork cambia sus mecanismos regularmente: precios de Connects, reglas de insignias, comportamiento de búsqueda, las funciones de IA en ambos lados del mercado. Cada habilidad cita sus fuentes para que puedas verificarlas tú mismo, y cada una marca dónde la guía oficial y los resultados de campo discrepan.

Si algo aquí ya no coincide con lo que ves en la plataforma, ese es el issue más valioso que puedes abrir. Las correcciones de freelancers en activo son lo que mantienen esto preciso, y son bienvenidas en inglés o Bahasa Indonesia.

## Licencia y descargos de responsabilidad

MIT. Úsalo, bifúrcalo, distribúyelo.

Este proyecto no está afiliado ni respaldado por Upwork. "Upwork" aparece de forma descriptiva, porque esa es la plataforma de la que trata la guía.

Construido por [Imam Abullaisi](https://github.com/abullaisi) y la comunidad Wargi Freelance (comunidad de freelancers indonesios, más de 950 miembros). El repositorio de lecciones del que creció este paquete llegará a continuación.
