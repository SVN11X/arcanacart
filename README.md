[Read this page in English](README.en.md)

# ArcanaCart

Analiza en tu computador tus copias de juegos de Game Boy Advance y escribe un informe de lo que encuentra.

![ArcanaCart identifica tu copia, busca datos dentro de ella y escribe un informe.](docs/images/overview.es.svg)

## La idea en un minuto

Tienes tu copia de un juego y una versión modificada por aficionados. Quieres saber qué cambió, sin alterar tus archivos originales y sin subirlos a internet.

Con ArcanaCart lo haces en tu equipo:

1. **🔎 Identifica.** Calcula la huella de tu copia para saber cuál es.
2. **🧩 Aplica.** Crea una copia nueva con el parche de la modificación.
3. **⚖️ Compara.** Muestra las diferencias entre dos archivos.
4. **📄 Revisa.** Abre un informe con lo leído, lo inferido y lo que falta.

No recupera el código original del juego ni una campaña completa. No trae juegos: tú pones tus propias copias.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| ROM | El archivo con la copia de un juego de consola. |
| Huella | Un código calculado desde un archivo. Si cambia un byte, cambia el código. |
| Parche UPS | Un archivo que guarda los cambios de una modificación. |
| Ejemplo sintético | Un archivo de prueba inventado para el proyecto. No es un juego. |

## Inicio rápido

Necesitas [Git](https://git-scm.com/downloads) y [Python](https://www.python.org/downloads/) 3.10 o superior, el programa que ejecuta el proyecto. Escribe esto en PowerShell, la ventana de órdenes de Windows:

```powershell
git clone https://github.com/SVN11X/arcanacart
cd arcanacart
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e .
arcanacart doctor
python examples/generate_synthetic.py --out workspace/demo
arcanacart pipeline --rom workspace/demo/synthetic.gba --profile fe8-us --tables workspace/demo/tables.json --out workspace/demo/analysis
```

Al terminar aparece `"status": "completed"`. Abre `workspace/demo/analysis/report.html` en el navegador. El ejemplo usa un archivo inventado, así que también verás un aviso de variante desconocida. En Linux, activa el entorno con `source .venv/bin/activate`.

## Un paso más: qué pasa por dentro

![El resultado separa lo que se leyó del archivo, lo que se infirió y lo que sigue sin saberse.](docs/images/evidence.es.svg)

El programa valida el archivo, busca bloques comprimidos y lee tablas cuya ubicación está documentada para esa copia exacta. El resultado separa lo que se leyó del archivo, lo que se infirió y lo que sigue sin saberse. No usa servicios externos ni envía datos.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver todas las guías, funciones y pruebas | [Referencia](docs/reference.md) |
| Instalarlo paso a paso | [Instalación](INSTALLATION.md) |
| Conocer cada orden | [Órdenes](CLI_REFERENCE.md) |
| Trabajar con FE7 y FE8 en Windows | [Guía de FE7 y FE8](EJECUTAR_FE7_FE8.md) |
| Entender el código | [Arquitectura](ARCHITECTURE.md) |

## Contribuir

Lee la [guía para contribuir](CONTRIBUTING.md) antes de proponer un cambio. No subas juegos ni contenido extraído de ellos.

## Licencia

El código usa la licencia [MIT](LICENSE), que permite usarlo y modificarlo. La licencia no cubre los contenidos que analices.
