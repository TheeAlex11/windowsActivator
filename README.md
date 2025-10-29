# ADVERTENCIA 🚨

**Este repositorio es únicamente para _fines educativos y demostrativos_.**  
Si vas a ejecutar o publicar este demo, asegúrate de que **todas** las llamadas que modifiquen el sistema (por ejemplo `os.system("slmgr ...")`) hayan sido **removidas o sustituidas por simulaciones**.

---

# Alex Windows Activator — (Versión educativa / simulador)

> Un demo visual y didáctico que muestra cómo construir una interfaz CLI atractiva en Python: ASCII-art, colores, menús anidados y animaciones de texto — todo **sin** realizar acciones dañinas.  
> Ideal para presentaciones, clases o como plantilla para crear herramientas CLI seguras.

---

![Header](capUno.png)
![Header](capDos.png)

---

## 🧭 Tabla de contenido
- Características
- Instalación
- Uso
- Estructura del repositorio

---

## ✨ Características
- Interfaz de consola con arte ASCII y menús anidados.
- Colores y efectos con `colorama` y `fade`.
- Función `slowprint()` para efectos de "teclado" / máquina.
- Flujo modular: fácil de leer y adaptar para otros demos CLI.
- Diseñado para ser educativo: la parte sensible está **simulada**.

---

## ▶️ Demo rápido

```bash
# Crear y activar entorno virtual (recomendado)
python -m venv venv
# Linux / macOS
source venv/bin/activate
# Windows
venv\Scripts\activate

pip install -r requirements.txt
python main.py
