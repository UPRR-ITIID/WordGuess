# WordGuess Battle Royale

<p align="center">
  <b>Juego multijugador de adivinanza de palabras en tiempo real estilo battle royale</b><br>
  Arquitectura cliente-servidor con salas de hasta 100 jugadores y eliminación por rondas.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-Web-green">
  <img src="https://img.shields.io/badge/Backend-API-blue">
  <img src="https://img.shields.io/badge/Realtime-WebSockets-orange">
  <img src="https://img.shields.io/badge/Architecture-Client%2FServer-lightgrey">
</p>

---

## Deployment (Demo en línea)

El proyecto cuenta con una versión funcional para demostración:

- Juego (Frontend + Backend): https://wordguessapi-1.onrender.com

> Esta instancia es de demostración y puede no estar siempre activa debido a limitaciones del hosting.

---

## Video de demostración

- https://www.youtube.com/watch?v=VqqqtuCVmk0

---

## Repositorios

- Frontend: https://github.com/Temu-Senior/WordGuessFrontend
- Backend: https://github.com/Temu-Senior/WordGuessAPI

---

## Resumen del proyecto

**WordGuess Battle Royale** es un juego multijugador en tiempo real donde hasta 100 jugadores compiten por adivinar la misma palabra secreta.

El sistema combina la mecánica clásica de Wordle con un enfoque competitivo estilo battle royale, donde los jugadores son eliminados por rondas hasta que solo queda un ganador.

---

## Problema que resuelve

Los juegos de palabras tradicionales suelen ser:

- Experiencias individuales
- Sin presión competitiva en tiempo real
- Limitados a progreso personal

Este proyecto introduce:

> Competencia masiva en tiempo real con eliminación progresiva basada en desempeño.

---

## Arquitectura del sistema

```text
Frontend (Web)  <-->  Backend (API + Realtime)
```

### Cliente (Frontend)

- Interfaz de usuario responsive (móvil, tablet y PC)
- Entrada de palabras en tiempo real
- Feedback visual estilo Wordle:
  - Verde → letra correcta
  - Amarillo → letra en posición incorrecta
  - Gris → letra no presente

- Reproducción de efectos de sonido
- Comunicación con backend en tiempo real

### Backend

- Gestión de salas (hasta 100 jugadores)
- Sistema de anfitrión (control de inicio)
- Lógica de eliminación por rondas
- Sincronización de estado de partida
- Validación de palabras y resultados

---

## Características principales

- Salas privadas con código
- Hasta 100 jugadores simultáneos
- Sistema de anfitrión
- Eliminación por rondas
- Último jugador en pie gana
- Feedback visual tipo Wordle
- Sonidos inmersivos:
  - Tick
  - Fanfarria
  - Acierto / error

- Diseño completamente responsive

---

## Stack tecnológico

**Frontend**

- HTML / CSS / JavaScript
- Lógica interactiva en cliente
- Comunicación en tiempo real

**Backend**

- API REST
- Sistema de juego en tiempo real
- Lógica de salas y sincronización

---

## Ejecución local

### Backend

```bash
cd WordGuessAPI
# instalar dependencias según el stack usado
# ejecutar servidor
```

### Frontend

```bash
cd WordGuessFrontend
# abrir index.html o correr servidor local
```

---

## Estructura del proyecto

```text
/frontend   Cliente web (UI + interacción)
/backend    API + lógica de juego en tiempo real
```

---

## Sobre el desarrollo

Proyecto desarrollado en la **Universidad Politécnica de la Región Ribereña (UPRR)** como parte de la materia **ITIID-24**.

---

## Créditos

Desarrollado por:

**Angel Eduardo Garcia Santa Cruz**
UPRR - ITIID
Abril 2026

---

## Impacto técnico

Este proyecto demuestra experiencia en:

- Sistemas multijugador en tiempo real
- Diseño cliente-servidor
- Sincronización de estado entre múltiples jugadores
- Lógica de eliminación competitiva
- Desarrollo full-stack web

---

## Trabajo futuro

- Sistema de ranking competitivo
- Chat en salas
- Mejora en escalabilidad (>100 jugadores)
- Sistema de estadísticas por jugador
- Optimización de latencia en tiempo real

---

## Licencia

Este proyecto es de uso académico y educativo.
