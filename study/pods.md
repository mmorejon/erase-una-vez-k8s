# Pods

> **Necesitas el libro.** Esta guía es el mapa del capítulo 4 de *Kubernetes: Érase Una Vez*. Las explicaciones están en el libro.
>
> **Descárgalo gratis:** <https://leanpub.com/erase-una-vez-kubernetes> (*paga-lo-que-puedas*, desde 0 €).
>
> Para estudiar con el tutor, copia el PDF en la carpeta `book/`.

## Objetivos

* Entender qué es un Pod y por qué es la unidad básica de Kubernetes.
* Crear, consultar y borrar un Pod a partir de un fichero YAML.
* Leer los registros (*logs*) y la descripción completa de un Pod.
* Personalizar una aplicación con variables de entorno.
* Entrar en un contenedor y trabajar con Pods de varios contenedores.

## Lee en el libro

Capítulo 4 — Pods de [*Kubernetes: Érase Una Vez*](https://leanpub.com/erase-una-vez-kubernetes), en este orden. Ejecuta los comandos de cada sección desde la raíz del repositorio.

| Sección | Ficheros |
|---------|----------|
| «Primer microservicio en marcha» | `pods/pod-01.yaml` |
| «Consultar los registros del microservicio» | `pods/pod-01.yaml` |
| «Obtener información del pod» | `pods/pod-01.yaml` |
| «Eliminar el pod creado» | `pods/pod-01.yaml` |
| «Utilizar variables de entorno» | `pods/pod-02.yaml` |
| «Acceder al microservicio» | `pods/pod-02.yaml` |
| «Múltiples microservicios en un pod» | `pods/pod-03.yaml` |
| «Actividades para practicar» | `ke pods` |

## Ficheros del repositorio

| Fichero | Para qué sirve |
|---------|----------------|
| `pods/pod-01.yaml` | Pod mínimo con un contenedor |
| `pods/pod-02.yaml` | El mismo Pod con variables de entorno |
| `pods/pod-03.yaml` | Pod con dos contenedores |

## Preguntas de comprobación

Contéstalas después de leer el capítulo.

1. ¿Por qué decimos que el Pod, y no el contenedor, es la unidad básica en Kubernetes?
2. Dos contenedores del mismo Pod, ¿tienen IPs distintas? ¿Cómo se comunican entre ellos?
3. ¿Qué campos son obligatorios para que un contenedor sea válido?
4. ¿Qué te indica la columna `READY` de `kubectl get pods` en un Pod con dos contenedores?
5. Si un Pod no arranca, ¿en qué parte de `kubectl describe` buscarías la causa primero?
6. Si defines una variable de entorno en un contenedor, ¿la ven los demás contenedores del Pod?
7. ¿Qué ocurre si ejecutas `kubectl logs` en un Pod con varios contenedores sin indicar `--container`?
8. ¿Qué inconvenientes de tamaño y seguridad tiene incluir herramientas como `sh` o `bash` en una imagen de producción?

## Actividades

Practica con [kubexercises](https://kubexercises.mmorejon.io/):

```text
ke pods ls --lang es
ke pods activity 1 --lang es
ke pods activity 1 --check
```

Hay 6 actividades. Resuélvelas en orden y comprueba cada una con `--check` antes de pasar a la siguiente. Si te atascas, pide una pista con `/pista ke pods activity N`.

## Para saber más

* Libro: [*Kubernetes: Érase Una Vez*](https://leanpub.com/erase-una-vez-kubernetes), capítulo 4 — Pods.
* Documentación oficial: [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) y [referencia de la API del Pod](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/).
* Fuera del libro: [contenedores efímeros](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/), para depurar Pods sin incluir herramientas en la imagen.

## ¿Echas algo en falta?

Escribe `/sugerencia` y el tutor te ayuda a enviar tu idea al autor. Sin IA, usa las [Ideas para futuras ediciones](https://github.com/mmorejon/erase-una-vez-k8s/discussions/categories/ideas-para-futuras-ediciones).
