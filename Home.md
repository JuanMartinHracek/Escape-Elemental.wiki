
# Propuesta del Proyecto: Elemental Escape

**Asignatura:** Laboratorio y Programación  
**Curso:** 6to año  
**Institución:** Escuela Técnica N° 35 D.E. 18 "Ing. Eduardo Latzina" — Especialidad Computación  
**Fecha:** 28/08/2026  

---

## Integrantes del Grupo
* **Luana Galván**
* **Juan Hracek**
* **Felipe Salinas**
* **Matías Siñani**
* **Marco Antonio Choquehuanca**

---

## 1. Introducción

### 1.1 Objetivo General
Diseñar y desarrollar un videojuego 2D de plataformas y puzzles cooperativo para dos jugadores, utilizando **Java** y el framework **LibGDX**, implementando un modo multijugador en red que permita a los jugadores coordinar las habilidades diferenciadas de sus personajes para avanzar a través de los niveles.

### 1.2 Objetivos Específicos
* Implementar un sistema de movimiento, salto y colisiones para dos personajes con físicas y comportamientos diferenciados.
* Desarrollar dos personajes con habilidades opuestas y complementarias: **Fuego** y **Agua**.
* Diseñar e implementar mecanismos interactivos como palancas, botones de presión, puertas y plataformas móviles.
* Construir aproximadamente **8 niveles jugables** con dificultad progresiva.
* Implementar un sistema de red cliente-servidor para sincronizar la partida en tiempo real.
* Desarrollar una interfaz de usuario (UI) propia con menú principal, selección de nivel, HUD y pantallas de victoria/derrota.

---

## 2. Descripción de la Propuesta

El videojuego estará compuesto por escenarios bidimensionales en los cuales dos jugadores deberán colaborar para avanzar simultáneamente.

### Comportamiento de los Personajes
* **Personaje de Fuego:**
  * Puede atravesar zonas de fuego.
  * No puede atravesar zonas de agua.
  * Activa mecanismos específicos de fuego.
* **Personaje de Agua:**
  * Puede atravesar zonas de agua.
  * No puede atravesar zonas de fuego.
  * Activa mecanismos específicos de agua.

### Sistema de Niveles
| Nivel | Característica Principal |
| :--- | :--- |
| **Nivel 1** | Introducción a los controles |
| **Nivel 2** | Primeros obstáculos |
| **Nivel 3** | Cooperación básica |
| **Nivel 4** | Palancas y puertas |
| **Nivel 5** | Plataformas móviles |
| **Nivel 6** | Puzzles combinados |
| **Nivel 7** | Mayor dificultad y precisión |
| **Nivel 8** | Nivel final con combinación de mecánicas |

---

## 3. Tecnologías y Arquitectura
* **Lenguaje de Programación:** Java (JDK 17+)
* **Framework Multimedia:** LibGDX
* **Motor de Física/Colisiones:** Box2D / Intersección de Rectángulos
* **Gestor de Proyecto y Dependencias:** Gradle
* **Arquitectura de Red:** Cliente-Servidor mediante Sockets