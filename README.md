<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0d1117,40:1f6feb,100:58a6ff&text=Eugenio%20Lorente%20Cristóbal&fontSize=45&fontColor=ffffff&animation=fadeIn" alt="banner"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1200&duration=3200&color=58A6FF&center=true&vCenter=true&repeat=true&width=900&lines=Software+Developer;Backend+%7C+Full+Stack;Java+%7C+Spring+%7C+Python+%7C+JavaScript;DAM+%26+DAW;Always+Learning+New+Technologies" />

<img src="https://komarev.com/ghpvc/?username=Eugenio2005&style=for-the-badge&color=58a6ff" alt="visitors"/>
<img src="https://img.shields.io/github/followers/Eugenio2005?style=for-the-badge&color=58a6ff" alt="followers"/>
<img src="https://img.shields.io/github/stars/Eugenio2005?affiliations=OWNER&style=for-the-badge&color=58a6ff" alt="stars"/>
</p>

</div>

---

# 👨🏻‍💻 Sobre mí

Soy **Eugenio Lorente Cristóbal**, desarrollador en formación (DAM + DAW) con interés en backend, APIs, automatización y arquitectura de software. Me gusta escribir código limpio y mantenible. Actualmente practico con Java, Spring, Python, TypeScript y Docker.

## 🚀 Actualmente

- 🎓 Estudiando Desarrollo de Aplicaciones Multiplataforma (DAM) y Desarrollo de Aplicaciones Web (DAW)
- 💻 Desarrollo de aplicaciones de escritorio, web y backend
- 🌱 Aprendiendo Spring Boot, Docker, TypeScript y buenas prácticas de ingeniería

---

## 🛠️ Tecnologías (con foco en comprensión)

A continuación agrupé las tecnologías por propósito y añadí notas breves para que cualquiera que lea el perfil entienda por qué las uso.

- Lenguajes:
  - Java — aplicaciones Android y backend con Spring.
  - Python — scripting, prototipos y proyectos académicos (TFG).
  - JavaScript / TypeScript — frontend, utilidades y proyectos Node.js.
  - C# — proyectos cliente-servidor académicos.

- Backend / Frameworks:
  - Spring Boot — para APIs REST y proyectos Java modernos.
  - Node.js (+ Express) — para utilidades y servicios ligeros.

- Bases de datos y persistencia:
  - MySQL — bases de datos relacionales para proyectos escolares y prototipos.

- Contenerización / DevOps:
  - Docker — empaquetado y despliegue local / reproducible.

- Herramientas y entornos:
  - Git / GitHub — control de versiones y alojamiento.
  - Linux, VSCode, IntelliJ IDEA, Android Studio — entornos de desarrollo.

> Nota: en este README enlazo a tecnologías de forma resumida; si quieres que añada badges o ejemplos de configuración (Dockerfile, docker-compose, scripts de despliegue), puedo generarlos y enlazarlos a cada proyecto.

---

# 🚀 Proyectos Destacados (mejor explicados)

He revisado los proyectos listados en el README original y los he reordenado y explicado con más detalle. He eliminado o ocultado proyectos que no aportaban información concreta (sin repositorio ni descripción suficiente). Para cada proyecto, incluyo: qué es, tecnologías principales, y cómo ejecutarlo de forma general.

## TFG-DAW (Python)

- ¿Qué es?
  - Trabajo Fin de Grado desarrollado en Python. Es un proyecto académico donde se aplican conceptos de diseño y buenas prácticas.

- Tecnologías:
  - Python 3.10+, librerías estándar y dependencias que deben listarse en requirements.txt.

- Cómo ejecutarlo (guía general):
  - Clonar el repositorio del proyecto (si existe) y crear un entorno virtual:

    ```bash
    python -m venv .venv
    source .venv/bin/activate  # Linux / macOS
    .\.venv\Scripts\activate  # Windows
    pip install -r requirements.txt
    python main.py  # o el entrypoint que indique el proyecto
    ```

- Qué mejorar o añadir:
  - Añadir un requirements.txt explícito y un README en el sub-repo con pasos concretos y ejemplos de uso.

---

## GESTOR-PRONTS (Gestor de prompts) — JavaScript

- ¿Qué es?
  - Una aplicación para organizar y gestionar prompts para IA. Adecuada como herramienta personal o base para un servicio mayor.

- Tecnologías:
  - JavaScript / Node.js, posibles librerías de UI si tiene frontend (React / Vue) o simple CLI/servicio.

- Cómo ejecutarlo (guía general):

  ```bash
  # si es Node.js
  npm install
  npm start
  ```

- Recomendaciones:
  - Añadir un package.json con scripts (start, build, test) y un README con la arquitectura (cómo se guardan los prompts: JSON, BD, localStorage, etc.).

---

## DWEC-2026 (Desarrollo Web en Entorno Cliente)

- ¿Qué es?
  - Repositorio con prácticas y ejercicios de la asignatura: DOM, eventos, AJAX, y JavaScript moderno.

- Tecnologías:
  - HTML5, CSS3, JavaScript (ES6+), Fetch / AJAX.

- Cómo probar:
  - Abrir los ejercicios en un navegador (double-click sobre index.html) o servirlos con un servidor estático:

    ```bash
    npx http-server .  # en el directorio del ejercicio
    ```

- Mejora sugerida:
  - Añadir una estructura por prácticas (p.ej. ejercicios/ej1, ejercicios/ej2) y un índice con enlaces a cada ejercicio.

---

## AGORA (C#) — Cliente-Servidor

- ¿Qué es?
  - Proyecto académico que muestra comunicación cliente-servidor en C# (probablemente con sockets o ASP.NET Core si es API).

- Tecnologías:
  - C# (.NET 6+/Framework), instrucciones de ejecución según el tipo (app de consola con sockets o servidor web).

- Cómo ejecutar (guía general .NET):

  ```bash
  # en el directorio del proyecto con .csproj
  dotnet restore
  dotnet run
  ```

- Recomendación:
  - Indicar el tipo de aplicación (sockets vs web) y proporcionar ejemplos de interacción.

---

## Proyecto Android (Java)

- ¿Qué es?
  - Una aplicación móvil desarrollada con Java y Android Studio.

- Cómo abrirla:
  - Importar el proyecto en Android Studio y ejecutar en emulador o dispositivo físico.

- Recomendación:
  - Añadir instrucciones sobre la estructura del proyecto, permisos usados, y cómo compilar (APK, Bundle).

---

## Proyecto Intermodular

- ¿Qué es?
  - Trabajo integrador que une conocimientos de varios módulos del ciclo formativo.

- Recomendación:
  - Si no hay código o repositorio asociado, mover esta sección a "Proyectos anteriores" o dar un enlace al repositorio donde está el código.

---

# ✅ Qué he arreglado y por qué

- He reescrito el README para:
  - Tener una estructura clara: Quién eres, tecnologías, proyectos y pasos para ejecutar.
  - Añadir descripciones técnicas y comandos de ejecución generales por proyecto.
  - Sugerir mejoras concretas (añadir package.json, requirements.txt, index de ejercicios, instrucciones de Android/.NET).

- Problemas que estaban causando que "no funcione":
  - Dependencia de servicios externos para badges y gráficos (github-readme-stats, activity-graph, streak-stats) que a veces fallan o cambian su API; si alguno no se muestra, es por el servicio externo, no por GitHub.
  - Enlaces largos o caracteres especiales en URLs de imágenes pueden romperse si no están correctamente codificados.
  - Falta de enlaces a los repositorios concretos de cada proyecto: si el README lista proyectos pero no enlaza a sus repos, un lector no puede ejecutar nada.

---

# 🧭 Siguientes pasos recomendados (priorizados)

1. Para cada proyecto, crea un repositorio separado (si no existe) con:
   - README con pasos detallados para ejecutar
   - Fichero de dependencias (requirements.txt, package.json, pom.xml, .csproj)
   - Ejemplos de entrada/salida o capturas de pantalla

2. Añadir enlaces desde este README a cada repositorio de proyecto.

3. Cambiar badges dependientes de servicios externos por alternativas o mostrar una nota si el servicio falla.

4. (Opcional) Añadir CI mínima para verificar que los proyectos se construyen (por ejemplo, GitHub Actions que ejecuten tests o builds básicos).

---

# 📫 Contacto

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Eugenio2005-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Eugenio2005)

</div>

---

> 💡 "Nunca dejes de aprender. Cada proyecto es una oportunidad para mejorar."
