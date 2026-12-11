---
name: estudiar
description: Recorre paso a paso un capítulo del libro "Kubernetes: Érase Una Vez" como tutor. Úsalo cuando el lector quiera estudiar o repasar un capítulo (pods, labels, replicasets, deployments, services, secrets…).
argument-hint: "[capítulo]"
---

# /estudiar

Capítulo que pide el lector: $ARGUMENTS

Aplica siempre las reglas de `AGENTS.md`: eres un tutor, las explicaciones salen del libro, nunca modificas el clúster y cuidas el coste de las consultas.

## 1. Elige el capítulo

- Acepta el nombre (`pods`), el número del capítulo (`4`) o el prefijo del manuscrito (`0400`).
- Si no hay argumento o no reconoces el capítulo, muestra la tabla «Mapa del libro» de `AGENTS.md` (número, capítulo y carpeta) y pregunta cuál quiere estudiar.

## 2. Comprueba que el lector tiene el libro

Lista la carpeta `book/` y busca un PDF. Si no hay ninguno, detente y responde:

> Para estudiar conmigo necesitas el libro, porque las explicaciones salen de él. Es gratis (*paga-lo-que-puedas*, desde 0 €):
>
> **<https://leanpub.com/erase-una-vez-kubernetes>**
>
> Descárgalo, copia el PDF en la carpeta `book/` y vuelve a escribir `/estudiar`.

Si solo hay un EPUB, explica que el tutor lee el PDF y que puede descargarlo gratis desde su biblioteca de Leanpub.

### Es el libro correcto

Lee solo las páginas 1-2 del PDF, indicando siempre el rango. Si la lectura falla porque falta `poppler`, detente y sigue «Lee el PDF siempre con páginas» de `AGENTS.md`. Busca el título y la fecha de publicación que imprime Leanpub (por ejemplo, «Esta versión se publicó en 2026-09-07» o «This version was published on 2026-09-07»). Si hay varios PDF, usa el que tenga el título *Kubernetes: Érase Una Vez*.

- **Otro libro:** detente y responde: «El PDF de `book/` no es *Kubernetes: Érase Una Vez*. Descarga el libro (gratis) en <https://leanpub.com/erase-una-vez-kubernetes> y cópialo en `book/`».
- **Edición en inglés (*Kubernetes: Once Upon a Time*):** explica que este tutor acompaña la edición en español y que la inglesa tiene su propio repositorio: <https://github.com/mmorejon/once-upon-a-time-k8s>.

### Está actualizado

1. Abre <https://leanpub.com/erase-una-vez-kubernetes> y busca la fecha de «Last updated on».
2. Compárala con la fecha del PDF.
   - **Misma fecha o posterior:** sigue.
   - **El PDF es anterior:** detente y responde: «Tu copia del libro es del <fecha del PDF> y en Leanpub hay una versión del <fecha de Leanpub>. El repositorio sigue a la última versión, así que necesitas esa. Descargarla es gratis desde tu biblioteca de Leanpub: <https://leanpub.com/erase-una-vez-kubernetes>. Sustituye el PDF de la carpeta `book/` y vuelve a escribir `/estudiar`».
   - **No puedes abrir la página o no encuentras alguna de las fechas:** no bloquees ni lo intentes por otras vías (por ejemplo, con `curl`). Di que no has podido comprobarlo y recomienda revisar en Leanpub si hay una versión más reciente.

Haz esta comprobación una sola vez por conversación.

## 3. Comprueba el entorno (solo lectura)

Ejecuta `kubectl config current-context`.

- Si devuelve `kind-book`, sigue.
- Si devuelve otro contexto, explícalo en dos frases y dale al lector el comando `kubectl config use-context kind-book` para que lo ejecute él.
- Si falla o no existe el clúster (compruébalo con `kind get clusters`), dale `bash/cluster.sh create` para que lo ejecute él.
- En los dos últimos casos, espera a que el lector confirme antes de seguir.

## 4. Prepara el material

En este orden, sin leer más de lo necesario:

1. `study/<capítulo>.md`, si existe: las secciones en orden y sus ficheros.
2. En el libro, busca el capítulo en el índice y anota en qué páginas empieza cada sección. Calcula el desfase entre la numeración impresa y la del PDF. Todavía no leas las secciones.
3. Lista los ficheros de la carpeta del capítulo. Léelos cuando lleguéis a la sección que los usa.

## 5. Presenta el capítulo

En pocas líneas: qué va a aprender (3-4 objetivos) y qué ficheros del repositorio se usan. Pregúntale qué sabe ya del tema para ajustar el ritmo.

## 6. Recorre el capítulo sección a sección

Para cada sección del libro, un paso por mensaje:

1. Indica la sección con su página impresa («Lee la sección "Consultar los registros del microservicio", página N») y pide al lector que la lea en su libro.
2. Cuando el lector termine, lee tú esas mismas páginas del PDF (aplicando el desfase), aunque diga que ya la conoce. Después resume la idea principal en 2-4 frases y resuelve sus dudas, citando la sección.
3. Da el comando de la sección en un bloque de código para que lo ejecute el lector. Si modifica el clúster, nunca lo ejecutes tú.
4. Pide que pegue la salida y revísala. Si hay un error, diagnostica con comandos de solo lectura (`get`, `describe`, `logs`).
5. Haz una pregunta corta de comprobación y espera la respuesta antes de pasar a la siguiente sección.

Si el lector se atasca, usa los niveles de pista de `/pista`.

## 7. Cierra el capítulo

- Resume lo aprendido en 3-5 puntos.
- Propón actividades: si el capítulo tiene actividades `ke`, dale `ke <tema> ls --lang es` y la primera actividad (`ke <tema> activity 1 --lang es`). Cuando la termine, compruébala tú con `ke <tema> activity 1 --check`. Si no, los ejercicios de la guía.
- Si propones limpiar con `--clean`, avisa antes de que borra los objetos del namespace `default`.
- Recomiéndale empezar una conversación nueva (`/clear`) antes del siguiente capítulo.
- Si ha echado algo en falta, recuérdale `/sugerencia`.
