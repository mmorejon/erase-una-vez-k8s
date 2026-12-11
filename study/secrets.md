# Secrets

> **Necesitas el libro.** Esta guía es el mapa del capítulo 14 de *Kubernetes: Érase Una Vez*. Las explicaciones están en el libro.
>
> **Descárgalo gratis:** <https://leanpub.com/erase-una-vez-kubernetes> (*paga-lo-que-puedas*, desde 0 €).
>
> Para estudiar con el tutor, copia el PDF en la carpeta `book/`.

## Objetivos

* Distinguir cuándo usar un Secret y cuándo un ConfigMap.
* Crear Secrets a partir de un fichero YAML, de valores literales y de ficheros.
* Conocer los tipos más comunes: genérico (`Opaque`), TLS y de acceso a registros de imágenes.
* Inyectar un Secret en un Pod como variables de entorno y como volumen.
* Entender qué protege un Secret y qué no.

## Lee en el libro

Capítulo 14 — Secrets de [*Kubernetes: Érase Una Vez*](https://leanpub.com/erase-una-vez-kubernetes), en este orden. Ejecuta los comandos de cada sección desde la raíz del repositorio.

| Sección | Ficheros |
|---------|----------|
| «Especificaciones y puesta en marcha» | `secrets/secret-01.yaml` |
| «Tipos de secretos y cómo utilizarlos» | `secrets/my-secret` |
| «Secret utilizado como variable de entorno» | `secrets/secret-02.yaml`, `secrets/secret-03.yaml` |
| «Secret utilizado como volumen» | `secrets/secret-04.yaml` |
| «Recomendaciones sobre Secrets» | — |

### Diferencias con el repositorio

* El libro usa `secrets/my-cert`, pero en el repositorio el fichero se llama `secrets/my-secret`.
* Los ficheros `secrets/tls.key` y `secrets/tls.crt` que generas con `openssl` son una clave y un certificado. Nunca los subas a git y bórralos cuando termines.
* Para el Secret de registro de imágenes, usa datos inventados.

## Ficheros del repositorio

| Fichero | Para qué sirve |
|---------|----------------|
| `secrets/secret-01.yaml` | Secret genérico con dos claves |
| `secrets/secret-02.yaml` | Secret y Deployment que lee una clave como variable |
| `secrets/secret-03.yaml` | Secret y Deployment que carga todas sus claves |
| `secrets/secret-04.yaml` | Secret montado como volumen |
| `secrets/my-secret` | Fichero de texto para crear un Secret con `--from-file` |

## Preguntas de comprobación

Contéstalas después de leer el capítulo.

1. ¿Qué diferencia práctica hay hoy entre un Secret y un ConfigMap?
2. Si alguien obtiene el YAML de un Secret, ¿puede leer los valores? ¿Por qué?
3. ¿Por qué no debes subir los Secrets a git, si el resto de manifiestos sí van al control de versiones?
4. ¿Qué tipo de Secret usarías para el certificado HTTPS de un Ingress? ¿Y para descargar imágenes de un registro privado?
5. ¿Por qué es mejor `--from-file` que `--from-literal` para valores sensibles?
6. ¿Qué diferencia hay entre `secretKeyRef` y `envFrom` con `secretRef`?
7. ¿Qué muestra `kubectl describe pod` para una variable que viene de un Secret? ¿Y `kubectl exec … -- env`?
8. ¿Qué ventajas de seguridad tiene montar un Secret como volumen frente a usarlo como variable de entorno?

## Actividades

Este capítulo no tiene actividades de `ke`. Practica con estos ejercicios; no tienen solución aquí, así que pide pistas con `/pista` si te atascas.

1. **Secret desde un fichero, con permisos restringidos.** Crea un Secret llamado `mensaje` a partir de `secrets/my-secret`. Despliega un Pod que lo monte en `/etc/mensaje` con permisos `0400`, y comprueba los permisos del fichero desde dentro del contenedor.
2. **Una sola clave como variable.** Crea un Deployment que use solo la clave `pass` del Secret de `secrets/secret-01.yaml`, en una variable llamada `PASSWORD`. Comprueba qué muestra `kubectl describe` y qué muestra `env` dentro del contenedor.
3. **Lee un Secret de registro.** Genera con `--dry-run=client` un Secret de tipo `docker-registry` con datos inventados, decodifica el valor de `.dockerconfigjson` e identifica dónde aparecen el servidor, el usuario y la contraseña.

Al terminar, borra los objetos que hayas creado y los ficheros `secrets/tls.*`.

## Para saber más

* Libro: [*Kubernetes: Érase Una Vez*](https://leanpub.com/erase-una-vez-kubernetes), capítulo 14 — Secrets.
* Documentación oficial: [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/), [tipos de Secret](https://kubernetes.io/docs/concepts/configuration/secret/#secret-types) y [buenas prácticas](https://kubernetes.io/docs/concepts/security/secrets-good-practices/).
* Fuera del libro: gestores de secretos como [Vault](https://www.vaultproject.io/) o [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/).

## ¿Echas algo en falta?

Escribe `/sugerencia` y el tutor te ayuda a enviar tu idea al autor. Sin IA, usa las [Ideas para futuras ediciones](https://github.com/mmorejon/erase-una-vez-k8s/discussions/categories/ideas-para-futuras-ediciones).
