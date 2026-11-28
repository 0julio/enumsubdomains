# enum_subdomains.sh

Script en Bash para **enumerar subdominios de forma pasiva** y comprobar cuáles responden por HTTP/HTTPS. Combina varias fuentes, elimina duplicados y genera dos listas listas para usar en otras herramientas.

## Características

- Enumeración pasiva usando tres fuentes:
  - [`assetfinder`](https://github.com/tomnomnom/assetfinder)
  - [`subfinder`](https://github.com/projectdiscovery/subfinder) (o `subdomainfinder` si existe en el PATH)
  - [crt.sh](https://crt.sh) (Certificate Transparency logs, vía `curl`)
- Normalización de resultados: minúsculas, sin comodines (`*.`), sin espacios y filtrado estricto al dominio objetivo.
- Eliminación de duplicados.
- Comprobación de hosts activos con [`httpx`](https://github.com/projectdiscovery/httpx), con *fallback* a `curl` (paralelizado con 40 procesos) si `httpx` no está instalado.
- Tolerante a herramientas ausentes: continúa con las fuentes disponibles.
- Limpieza automática de archivos temporales y manejo de `Ctrl+C`.

## Requisitos

| Herramienta | Obligatoria | Notas |
|---|---|---|
| `bash` | Sí | Usa `set -euo pipefail` |
| `curl` | Sí | Necesaria para crt.sh y para el *fallback* de comprobación |
| `grep` con soporte `-P` (GNU grep) | Sí | Usado para parsear crt.sh. En macOS instala `ggrep` o `grep` de GNU |
| `assetfinder` | No | Fuente opcional |
| `subfinder` / `subdomainfinder` | No | Fuente opcional |
| `httpx` | No | Si no está, se usa `curl` |

> Se necesita al menos una fuente para obtener resultados; crt.sh siempre se consulta.

### Instalación de dependencias opcionales

```bash
go install github.com/tomnomnom/assetfinder@latest
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
```

Asegúrate de que `$(go env GOPATH)/bin` esté en tu `PATH`.

## Instalación

```bash
git clone <URL_DEL_REPOSITORIO>
cd <carpeta>
chmod +x enum_subdomains.sh
```

## Uso

```bash
./enum_subdomains.sh <dominio>
```

Ejemplo:

```bash
./enum_subdomains.sh example.com
```

## Salida

Los archivos se generan en el directorio desde el que se ejecuta el script:

| Archivo | Contenido |
|---|---|
| `subdomains.txt` | Todos los subdominios únicos encontrados |
| `alive_subdomains.txt` | Subdominios que responden por HTTP/HTTPS |

Ejemplo de salida en consola:

```
[*] Running assetfinder for: example.com
[*] Running subfinder for: example.com
[*] Querying crt.sh for: example.com
[*] Combining results and removing duplicates...
[+] Results written to: subdomains.txt
[+] Total unique subdomains: 42
[*] Checking live hosts with httpx...
[+] Live hosts saved to: alive_subdomains.txt
✅ Enumeration complete.
```

## Cómo funciona

1. Valida que se pase exactamente un argumento (el dominio).
2. Comprueba qué herramientas están disponibles.
3. Ejecuta cada fuente y guarda su resultado en un directorio temporal.
4. Une los resultados, los normaliza y filtra solo los que terminan en `.<dominio>`.
5. Guarda la lista final en `subdomains.txt`.
6. Verifica cuáles están activos (`httpx` o `curl`) y los guarda en `alive_subdomains.txt`.
7. Borra los archivos temporales.

## Limitaciones y notas

- El análisis de crt.sh depende del formato HTML de la página; si cambia, puede dejar de extraer resultados.
- crt.sh puede ser lento o devolver errores/límites de tasa; en ese caso el script continúa con las otras fuentes.
- El *fallback* con `curl` solo comprueba que el host responda a una petición `HEAD`; es menos completo que `httpx`.
- El dominio raíz (`example.com`) no se incluye, solo sus subdominios.
- Las comprobaciones de hosts activos envían tráfico directo a los objetivos (no es 100 % pasivo).

## Aviso legal

Úsalo únicamente sobre dominios que sean de tu propiedad o para los que tengas **autorización expresa** (por ejemplo, programas de *bug bounty* o auditorías contratadas). El autor no se hace responsable del uso indebido de esta herramienta.

## Licencia

Añade aquí la licencia de tu elección (por ejemplo, MIT).
