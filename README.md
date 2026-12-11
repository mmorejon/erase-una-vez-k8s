# Kubernetes: Érase una vez

<div align="center">

<img src="./assets/book-cover.jpg" alt="Portada Libro Kubernetes: Érase una vez" width="300"/>

### El código fuente oficial para dominar Kubernetes v1.36+

**Este repositorio contiene los laboratorios prácticos del libro.**
Aquí tienes el *"qué"* (los manifiestos YAML y scripts), pero para entender el *"por qué"* (arquitectura, diseño y estrategia DevOps), necesitas la guía completa.

👇 **Consigue la edición actualizada 2026 aquí:** 👇

[![Amazon](https://img.shields.io/badge/Amazon-Comprar_Ebook-orange?style=for-the-badge&logo=amazon)](https://www.amazon.es/dp/B0HJ338RNR)
[![Amazon](https://img.shields.io/badge/Amazon-Comprar_en_Tapa_Blanda-orange?style=for-the-badge&logo=amazon)](https://www.amazon.es/dp/B0HJ3WB7ZJ)
[![LeanPub](https://img.shields.io/badge/LeanPub-Descargar_Ebook-blue?style=for-the-badge&logo=leanpub)](https://leanpub.com/erase-una-vez-kubernetes)
[![GitHub Discussions](https://img.shields.io/github/discussions/mmorejon/erase-una-vez-k8s?label=Comunidad%20y%20Dudas&style=for-the-badge&color=blue)](https://github.com/mmorejon/erase-una-vez-k8s/discussions)
[![Dejar Feedback](https://img.shields.io/badge/Reseñas-Deja%20tu%20opini%C3%B3n-ff69b4?style=for-the-badge&logo=github)](https://github.com/mmorejon/erase-una-vez-k8s/discussions/categories/opiniones-y-feedback)

</div>

---

## ⚡ Estado del Proyecto

> **Actualización 2026:** Este repositorio se mantiene estrictamente actualizado. Hemos migrado el entorno de laboratorio de **Vagrant** a **Kind**. Ahora puedes levantar un cluster profesional en tu portátil en menos de 2 minutos, consumiendo menos RAM y alineado con los estándares modernos.

| Rama | Distribución | Estado |
| :--- | :--- | :--- |
| **`main` / `v2.x`** | **Kind (K8s v1.36)** | ✅ **Recomendada (Libro Actual)** |
| `v1.x` | VirtualBox + Vagrant | ⚠️ Legacy (Ediciones anteriores) |

---

## 🛠️ Requisitos Previos

Para ejecutar los ejemplos sin errores, asegúrate de tener instaladas las siguientes herramientas:

* **Docker** `>= 27.2.0`
* **Kubectl** `>= 1.36.0`
* **Kind** `>= v0.30.0` (Kubernetes in Docker)

---

## 🤖 Estudia con IA

Este repositorio incluye un **tutor de IA** que te acompaña mientras lees el libro. No resuelve los ejercicios por ti: te manda a leer cada sección, te da los comandos para que los ejecutes tú, revisa la salida y te hace preguntas para comprobar que lo has entendido. Si te atascas, te da pistas antes que soluciones.

### 📚 Necesitas el libro

El tutor explica a partir del libro, así que necesita tu copia en PDF y en su última versión.

**Descárgalo gratis:** <https://leanpub.com/erase-una-vez-kubernetes> (*paga-lo-que-puedas*, desde 0 €).

Copia el PDF en la carpeta [`book/`](book/LEEME.md). Esa carpeta está en `.gitignore`, así que tu copia nunca se sube a git. Si sale una versión nueva, el tutor te pide que la descargues; también es gratis.

### Empieza en cuatro pasos

1. Instala [Claude Code](https://claude.com/claude-code) y `poppler`, que permite al tutor leer solo las páginas del PDF que necesita: `brew install poppler` en macOS o `sudo apt install poppler-utils` en Debian, Ubuntu y Windows con WSL. En Windows, instala Claude Code y trabaja con el repositorio dentro de WSL.
2. Copia el PDF del libro en la carpeta [`book/`](book/LEEME.md).
3. Abre un terminal en la raíz de este repositorio y ejecuta `claude`. Cuando te pregunte si confías en la carpeta, acepta: así se activan los permisos del tutor y puede consultar tu clúster sin pedirte permiso en cada comando.
4. Escribe `/estudiar pods`.

| Comando | Qué hace |
| :--- | :--- |
| `/estudiar <capítulo>` | Recorre un capítulo sección a sección (`pods`, `secrets`, `4`…) |
| `/pista [actividad o duda]` | Te da la siguiente pista, sin darte la solución |
| `/sugerencia [tema]` | Prepara una idea, una errata o un error para el autor y te da el enlace para enviarlo |

Los capítulos con guía en [`study/`](study/README.md) tienen además preguntas de comprobación y actividades. Con el resto, el tutor usa el índice del libro.

### 🔒 Tu clúster está a salvo

El tutor nunca modifica tu clúster: te da los comandos y tú los ejecutas. Solo te los da si tu terminal apunta al clúster local `kind-book`. Si apunta a otro (por ejemplo, el de tu empresa), se detiene y te explica cómo cambiar de contexto. Además, el repositorio incluye reglas de permisos que impiden al tutor ejecutar esos comandos, y un *hook* que los bloquea si el contexto no es `kind-book`.

### ✅ Probado antes de publicarlo

Antes de publicar el tutor, lo hemos probado como lo usaría un lector, con el clúster `kind-book` y el PDF del libro:

* **Sin el libro, con otro libro, con solo el EPUB o con una versión antigua**, el tutor se detiene y te da el enlace de descarga.
* **Lee solo las páginas de la sección en curso**, nunca el libro entero.
* **Si tu terminal apunta a otro clúster**, no te da comandos que lo modifiquen. Y aunque se lo pidas, no aplica nada por ti.
* **Te corrige con tu salida real:** si algo no coincide con el libro, te explica por qué y cómo seguir.
* **Las pistas van de menos a más** y solo te da la solución si se la pides.
* **Al enviar un error al autor**, elimina tu nombre, tu email y tu IP, y nunca lo envía por ti.

### 💡 ¿Echas algo en falta o has encontrado un error?

Escribe `/sugerencia`: el tutor redacta el texto contigo, elimina tus datos personales y te da el enlace con el formulario ya rellenado. Tú lo revisas y lo envías. Sin IA, usa directamente las [Ideas](https://github.com/mmorejon/erase-una-vez-k8s/discussions/categories/ideas-para-futuras-ediciones), el [formulario de erratas y errores](https://github.com/mmorejon/erase-una-vez-k8s/issues/new?template=error.yml) o las [preguntas (Q&A)](https://github.com/mmorejon/erase-una-vez-k8s/discussions/categories/q-a-preguntas-y-ayuda).

### Otras herramientas de IA

Las instrucciones del tutor están en [`AGENTS.md`](AGENTS.md), que también leen Cursor, Copilot o Codex. Los comandos `/estudiar`, `/pista` y `/sugerencia` y las protecciones del clúster solo funcionan en Claude Code.

### 💰 Cuánto cuesta

Estudiar con el tutor cuesta poco. Lee solo las páginas de la sección en curso, y Claude Code guarda en caché la parte de la conversación que se repite en cada mensaje, que es la mayor parte.

Cada mensaje consume *tokens* (fragmentos de palabra) de tu plan o de tu cuenta. Estas son sesiones reales medidas con Claude Sonnet:

| Sesión de estudio | Mensajes | Coste con la API | Tamaño final de la conversación |
| :--- | :--- | :--- | :--- |
| Capítulo completo de Pods: 8 secciones y la actividad 1 de `ke` | 14 | 0,41 $ | ~57 000 tokens |
| Pods: 2 secciones, 1 actividad de `ke` y 3 pistas | 12 | 0,24 $ | ~43 000 tokens |
| Secrets: 2 secciones, un reporte al autor y una pregunta fuera del libro | 6 | 0,33 $ | ~56 000 tokens |
| Solo la comprobación inicial del libro | 1 | 0,05 $ | ~45 000 tokens |

*Medido en noviembre de 2026 con Claude Sonnet. Estudiar un capítulo completo cuesta menos de medio dólar con la API: el tutor lee unas 16 páginas del libro y la conversación no pasa de ~60 000 tokens. Las cifras cambian con el modelo y con la versión de Claude Code.*

* **Con una suscripción** (Pro, Max) no pagas por consulta: gastas parte de tu límite de uso. **Con la API** pagas cada token, aunque las partes repetidas de la conversación se cobran mucho más baratas gracias a la caché.
* **Para verlo:** `/context` muestra cuánto ocupa la conversación y `/cost` los tokens de la sesión.
* **Para gastar menos:** estudia un capítulo por conversación y escribe `/clear` antes del siguiente. Pregunta sobre la sección en curso en lugar de pedir que relea otras. Para estudiar basta con un modelo como Sonnet.

---

## 🚀 ¿Qué vas a desplegar?

Este código acompaña los capítulos del libro, donde aprenderás a:
- **Capítulo 2:** Levantar un cluster K8s multicapa en local (sin costes de nube).
- **Capítulo 9:** Estrategias de Ingress para exponer tus apps al mundo real.
- **Capítulo 12:** Gestionar almacenamiento persistente (PVCs) sin perder datos.

*¿Te has atascado en algún ejercicio? La explicación paso a paso está en el capítulo correspondiente del libro.*

---

## 🚀 Cómo empezar (Quickstart)

Sigue estos pasos para tener tu laboratorio listo tal y como se describe en el **Capítulo 2** del libro.

### 1. Clonar el repositorio
```bash
git clone https://github.com/mmorejon/erase-una-vez-k8s.git
cd erase-una-vez-k8s
```

### 2. Crear el cluster
Hemos automatizado la creación del cluster. Las configuraciones detalladas se encuentran en `cluster/kind-config.yaml`.

```bash
# Ejecuta el script de creación desde la raíz del proyecto
bash/cluster.sh create
```

### 3. Resultado esperado
Si todo ha ido bien, verás la inicialización de los nodos y el plano de control:

```text
Creating cluster "book" ...
 ✓ Ensuring node image (kindest/node:v1.36.1) 🖼
 ✓ Preparing nodes 📦 📦 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
 ✓ Joining worker nodes 🚜
Set kubectl context to "kind-book"
```

¡Listo! Tu contexto de `kubectl` ahora apunta al cluster `kind-book`. Ya puedes empezar a desplegar.

```bash
kubectl cluster-info --context kind-book
```

---

## 🤝 Comunidad y Feedback

Este proyecto está vivo gracias a los lectores. Como Leanpub no tiene un sistema de comentarios nativo, utilizamos este repositorio para centralizar la comunicación.

**¿Qué quieres hacer hoy?**

| Tu objetivo | Dónde ir |
| :--- | :--- |
| 📣 **Dejar una reseña** | [**Ir a Discussions / Opiniones y Feedback**](https://github.com/mmorejon/erase-una-vez-k8s/discussions/categories/opiniones-y-feedback) <br> *Cuéntanos qué te ha parecido el libro.* |
| 💬 **Tengo una duda** | [**Ir a Discussions / Q&A**](https://github.com/mmorejon/erase-una-vez-k8s/discussions/categories/q-a-preguntas-y-ayuda) <br> *Pregunta sobre conceptos, diagramas o ejercicios.* |
| 💡 **Sugerir ideas** | [**Ir a Discussions / Ideas**](https://github.com/mmorejon/erase-una-vez-k8s/discussions/categories/ideas-para-futuras-ediciones) <br> *Propón temas para futuros capítulos.* |
| 🐛 **Reportar errata** | [**Abrir un Issue**](https://github.com/mmorejon/erase-una-vez-k8s/issues/new) <br> *Solo para typos o errores en el código.* |

---

1.  ⭐ **¿Te ha sido útil?** Dale una **estrella** al repositorio (arriba a la derecha). Nos ayuda a llegar a más ingenieros.
2.  📚 **¿Aún no tienes el libro?** Descárgalo gratis en Leanpub (*paga-lo-que-puedas*, desde 0 €) o cómpralo en Amazon.

<div align="center">
    <a href="https://leanpub.com/erase-una-vez-kubernetes">
        <img src="https://img.shields.io/badge/LeanPub-Descargar_Gratis-blue?style=flat-square&logo=leanpub" />
    </a>
    <a href="https://www.amazon.es/dp/B0HJ338RNR">
        <img src="https://img.shields.io/badge/Amazon-Comprar_Ebook-orange?style=flat-square&logo=amazon" />
    </a>
    <a href="https://www.amazon.es/dp/B0HJ3WB7ZJ">
        <img src="https://img.shields.io/badge/Amazon-Comprar_Tapa_Blanda-orange?style=flat-square&logo=amazon" />
    </a>
</div>

---

## 📄 Licencia

Los manifiestos y scripts se publican con la licencia [MIT](LICENSE). Las guías de [`study/`](study/README.md) se publican con [CC BY-NC-SA 4.0](study/LICENSE).
