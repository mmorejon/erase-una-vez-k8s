# Tu copia del libro

El tutor de IA necesita tu copia del libro *Kubernetes: Érase Una Vez*: las explicaciones salen de él. Copia aquí tu PDF.

El tutor solo lee el PDF. Si tienes el EPUB, descarga también el PDF desde tu biblioteca de Leanpub, es gratis.

Para leer solo las páginas que necesita, el tutor usa `poppler`. Instálalo una vez: `brew install poppler` en macOS o `sudo apt install poppler-utils` en Debian, Ubuntu y Windows con WSL.

El tutor compara la fecha de tu PDF con la última versión publicada en Leanpub y solo trabaja con la última. Si hay una más reciente, descárgala (es gratis) y sustituye el fichero de esta carpeta.

1. Descarga el libro en Leanpub: <https://leanpub.com/erase-una-vez-kubernetes>. Puedes pagar lo que quieras, desde 0 €.
2. Copia el fichero en esta carpeta, por ejemplo `book/erase-una-vez-kubernetes.pdf`.
3. Abre el tutor desde la raíz del repositorio y empieza con `/estudiar pods`.

Esta carpeta está en `.gitignore`: tu copia del libro nunca se sube a git ni se comparte. Solo este fichero forma parte del repositorio.

Sin el libro, el tutor no empieza a estudiar. Las guías de `study/` son solo el mapa de cada capítulo.
