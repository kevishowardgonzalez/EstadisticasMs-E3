## Observabilidad, Seguridad y Toma de Decisiones (IE4)

Para que nuestro microservicio **EstadisticasMs** funcione de forma confiable en la nube, integramos herramientas automáticas de revisión, pruebas y monitoreo dentro de nuestro flujo de trabajo en GitHub Actions. De esta manera, ningún cambio llega a los usuarios sin haber sido validado antes.

### 1. ¿Cómo se integran las herramientas en el flujo de trabajo?

Cada vez que subimos un cambio al repositorio, el pipeline ejecuta automáticamente las siguientes etapas en orden:

1. **Pruebas y cobertura (JUnit + JaCoCo):** Verifica que el código haga lo que corresponde y mide qué porcentaje del proyecto está cubierto por pruebas automáticas.
2. **Revisión de seguridad (Snyk):** Analiza las librerías del proyecto para detectar fallas de seguridad conocidas antes de empaquetar la aplicación.
3. **Calidad del código (SonarCloud):** Revisa que el código sea limpio, sin errores ocultos ni malas prácticas, bloqueando el avance si no cumple con los estándares mínimos (Quality Gate).
4. **Empaquetado y publicación (Docker + GitHub Container Registry):** Crea la imagen del microservicio, realiza una prueba rápida de funcionamiento (Smoke Test) y la deja disponible en la nube.
5. **Despliegue y monitoreo (AWS EKS + AWS CloudWatch):** Publica el microservicio en nuestro clúster de Kubernetes con dos réplicas activas y registra en tiempo real el uso de procesador (CPU), el estado de los contenedores y los registros de actividad (logs).

### 2. ¿Cómo nos ayudan estas herramientas a tomar decisiones técnicas?

Gracias a los paneles de control y reportes automáticos, el equipo ya no toma decisiones a ciegas, sino basándose en datos reales:

* **Detener cambios riesgosos a tiempo:** Si Snyk detecta una vulnerabilidad crítica o SonarCloud marca que la calidad bajó, el pipeline se detiene automáticamente. Esto nos permite corregir el problema antes de que afecte el entorno productivo.
* **Mejorar las pruebas del código:** Al revisar el porcentaje de cobertura en SonarCloud y JaCoCo, identificamos qué partes del microservicio necesitan más pruebas antes de agregar nuevas funcionalidades.
* **Controlar el rendimiento y escalar recursos:** Con el panel de **AWS CloudWatch (`MonitoreoE3`)** observamos cómo responde el microservicio bajo carga (por ejemplo, cuando el uso de CPU subió a 67,4% durante las pruebas de estrés). Esto nos permite decidir si es necesario aumentar la capacidad de los servidores o agregar más réplicas.
* **Medir la rapidez de entrega:** Con el resumen de métricas en GitHub Actions conocemos cuánto tarda cada despliegue en segundos, ayudándonos a detectar si alguna actualización volvió más lento el proceso.

---

## Evidencias de Ejecución (`evidencias/`)

Todas las capturas de pantalla que respaldan el funcionamiento del pipeline, la seguridad, el despliegue en Amazon EKS y los paneles de monitoreo se encuentran almacenadas en la carpeta **[`evidencias/`](./evidencias)** de este repositorio, organizadas según los indicadores de la rúbrica:

* **IE1 (Monitoreo y Logs):** Visualización de registros de actividad (logs), disponibilidad y métricas de estado del microservicio en AWS CloudWatch y Kubernetes.
* **IE2 (Despliegue Orquestado en la Nube):** Clúster **EstadisticasEKS** activo en Amazon EKS, imagen publicada en **GitHub Packages** (`ghcr.io`), pods en estado `1/1 Running` y servicio `LoadBalancer` operativo.
* **IE3 (Dashboards con Métricas CI/CD):** Panel **`MonitoreoE3`** en AWS CloudWatch (uso de CPU en reposo y bajo prueba de estrés), métricas de tiempo de despliegue en GitHub Actions y cobertura de pruebas en SonarCloud / JaCoCo.
* **IE5 (Políticas de Cumplimiento):** Reglas de protección de rama (*Branch Protection*) en `main`, análisis estático de calidad en SonarCloud y escaneo de dependencias en Snyk.
* **IE6 (Detención Automática del Pipeline):** Evidencia de bloqueo automático en GitHub Actions cuando el *Quality Gate* de SonarCloud detecta incidencias antes del despliegue.

## Declaración de Uso de Inteligencia Artificial

Ese utilizó **Google Gemini** como herramienta de apoyo para:
* Resolver errores de Kubernetes y GitHub Actions.
* Guia en AWS 
* Guia en algunos errores presentados en EKS (duplicidad de nodeS).



---

## Reflexiones 
Esta unidad me agrado mucho profesor, espero que este bien todo.