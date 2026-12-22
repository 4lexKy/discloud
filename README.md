[Versión 0.7.3]: #
# discloud - Nube distribuida privada de código abierto

<p align="center">
  <a href="https://en.cppreference.com/w/cpp/17">
    <img src="resources/readme/C++-17-royalblue.style.plastic.svg" alt="C++17">
  </a>
  <a href="https://www.gnu.org/software/make/manual/make.html">
    <img src="resources/readme/Make-4.4.1-yellow.style.plastic.svg" alt="Make 4.4.1">
  </a>
  <a href="https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html">
    <img src="resources/readme/License-GPLv2-green.style.plastic.svg" alt="GPLv2">
  </a>
</p>

Discloud ([discloud.es](https://discloud.es)) es una nube distribuida, auto-hospedada (self-hosted), independiente y de código abierto. Estas características la hacen única:
- Distribuida -> Los datos están en distintos lugares, resiliente ante fallos
- Privada (self-hosted) -> Posees tus propios datos, tienes pleno control
- Independiente -> No necesita servicios de terceros para poder funcionar
- Código abierto -> Puedes revisar el código que ejecutarás

---
## Estado del proyecto
Estamos en los inicios del desarrollo del proyecto. Se ha dedicado mucho tiempo y esfuerzo para que todo funcione lo mejor posible. Actualmente se dispone de una muy buena base sobre la que seguir construyendo esta nube única

### Ficheros
- discloud.cpp: Fichero principal del proyecto (servidor)
- clienteDiscloud.cpp: Fichero principal del proyecto (cliente)
- namespaces.hpp: Fichero que incluye cabeceras comunes a ficheros
- includes.hpp: Fichero que contiene includes comunes a ficheros
- makefile: Fichero Make para compilar de diferentes modos.
- discloudLib/ : Directorio que contiene las librerías de Discloud
- estructuras/ : Directorio que contiene las estructuras de Discloud
- utilidades/ : Directorio que contiene librerías con utilidades para Discloud
- LICENSE: contenido de la licencia
- README.md: información del proyecto
- .gitignore: define elementos a ignorar

---
## Instalación
En el estado actual del proyecto no necesita instalación

### Lenguaje
- `C/C++`
- `Make`

### Dependencias

Programa en C++ sin dependencias externas: utiliza únicamente la librería estándar de C++ y llamadas a POSIX.

- **Librería estándar de C++**: `iostream`, `fstream`, `string`, `vector`,
  `chrono`, `thread`, `experimental/filesystem`
- **Cabeceras de compatibilidad C**: `cstring`, `cstdio`, `ctime`
- **POSIX** (solo sistemas unix-like): `fcntl.h`, `unistd.h`,
  `sys/types.h`, `sys/stat.h`, `dirent.h`

### Sistemas operativos compatibles
Probado en:
- Debian

---
## Uso
[próximamente]

---
## Licencia
Este proyecto está licenciado bajo GPLv2 - consulta el archivo LICENSE para más detalles.

---
## Autor
>**Alex**
- Github: [https://github.com/4lexKy](https://github.com/4lexKy)
- Email: [alex.correu@pm.me](mailto:alex.correu@pm.me)

---
