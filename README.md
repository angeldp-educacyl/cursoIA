[README.md](https://github.com/user-attachments/files/36618059/README.md)
# Cuaderno de prompts: IA práctica para docentes de Secundaria y FP

[![Licencia: CC BY-SA 4.0](https://img.shields.io/badge/Licencia-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.es)

Repositorio del curso de formación del profesorado **«IA práctica para docentes de Secundaria y FP: de la burocracia al aula»**, impartido en el **IES Galileo – CFIE de Valladolid** (noviembre de 2026).

Contiene una web estática autocontenida con la colección completa de *prompts* listos para copiar, flujos de trabajo, agentes, cuadernos de NotebookLM, guías de referencia y las presentaciones de apoyo en PDF de las cuatro sesiones presenciales.

**Acceso a la web del cuaderno:** https://angeldominguez-glitch.github.io/cursoIA/

---

## Contenido del curso y presentaciones

| Pestaña | Contenidos principales | Presentación |
| :--- | :--- | :--- |
| **Sesión 1** | Fundamentos (*tokens*, modelo R-C-T-F), modo Lienzo (*Canvas / Pages*), atención a la diversidad (DUA), burocracia exprés (correos, actas, extraescolares) y programación didáctica (FP por RA/CE y LOMLOE). | [Sesión 1 (PDF)](presentaciones/sesion-01.pdf) |
| **Sesión 2** | Cuadernos y agentes con fuentes cerradas (*Copilot Notebooks*, *Proyectos*, *NotebookLM*), reconstrucción OCR de documentos escaneados, generación de ilustraciones homogéneas, citación honesta y formularios en Microsoft Forms. | [Sesión 2 (PDF)](presentaciones/sesion-02.pdf) |
| **Sesión 3** | Independencia tecnológica (*Paquete Universal de Fuentes* y *System Prompt Multimodo*), auditoría cruzada de calidad, gamificación (*CTFs* y *Escape Rooms* en Teams/Classroom), simuladores interactivos (*Canvas / Artifacts*) y bancos de preguntas (Aiken y Moodle GIFT). | [Sesión 3 (PDF)](presentaciones/sesion-03.pdf) |
| **Sesión 4** | Rescate documental a Markdown, importación masiva de tests (Moodle, MS Forms y Google Forms vía Apps Script), evaluación en 3 niveles (rúbricas importables, Proyecto Intermodular y estadística grupal), seguridad RGPD e IA local (*LM Studio*), dictado por voz e integridad académica (*Prompt Injection*, detectores y marco MIAE/AIAS). | [Sesión 4 (PDF)](presentaciones/sesion-04.pdf) |
| **Extras** | «Mochila digital docente»: agentes y cuadernos listos para clonar, caja de herramientas recomendadas con ventajas para cuentas `@educa.jcyl.es` y guías normativas oficiales (AI Act, AEPD, INTEF, MIAE/AIAS). | — |

---

## Estructura del repositorio

```text
.
├── .github/workflows/static.yml   # Despliegue automático en GitHub Pages
├── presentaciones/                # Presentaciones de apoyo en PDF (sesion-01.pdf a sesion-04.pdf)
├── index.html                     # Web autocontenida del cuaderno de prompts
├── LICENSE                        # Licencia Creative Commons CC BY-SA 4.0
└── README.md                      # Documentación del repositorio
```

---

## Regla de oro sobre privacidad (RGPD)

Todos los *prompts* están diseñados para trabajar con datos anonimizados. **Nunca introduzcas nombres reales, apellidos, DNI, calificaciones identificables ni datos médicos o NEAE de alumnado en herramientas en la nube.** Utiliza códigos (`Alumno_01`) o ejecuta los flujos en local sin conexión mediante **LM Studio**.

---

## Características técnicas y reutilización

El proyecto es una aplicación web estática ligera sin dependencias de compilación:

* **`index.html`**: HTML5 semántico, CSS3 con soporte nativo para modo oscuro e impresión, navegación accesible por pestañas con teclado y botón de copiado rápido en cada *prompt*.
* **Despliegue automático**: cualquier cambio en la rama `main` se publica automáticamente en GitHub Pages mediante GitHub Actions.

### Cómo adaptar este repositorio a tu centro

1. Haz un **Fork** de este repositorio o descarga su contenido.
2. Edita `index.html` y sustituye o adapta los *prompts* y archivos de `presentaciones/` a tu etapa o especialidad.
3. Activa **Settings → Pages → Source: GitHub Actions** en tu repositorio para publicar tu propia versión.

---

## Autoría y declaración de uso de IA

* **Autoría:** Ángel Tomás Domínguez Pequeño (Valladolid, noviembre de 2026).
* **Uso responsable de IA:** El diseño pedagógico, la ingeniería de *prompts* y las pruebas de seguridad han sido desarrollados y validados por el autor con asistencia analítica y de estructuración de Google Gemini, Claude, ChatGPT y Microsoft Copilot. Las presentaciones de apoyo del curso se han maquetado con Gemini Notebook.

## Licencia

Este repositorio y todos sus contenidos se distribuyen bajo licencia **Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)**. Puedes compartir, copiar y adaptar libremente el material para cualquier fin siempre que reconozcas la autoría original y distribuyas las obras derivadas bajo la misma licencia. Consulta el archivo [`LICENSE`](LICENSE) para más detalles.
