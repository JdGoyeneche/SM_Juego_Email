# SM_Juego_Email
# 🎮 Mini Juego en Unity con Notificaciones por Email (SMTP)

## 📌 Descripción

Este proyecto consiste en un mini-videojuego desarrollado en Unity que integra un sistema de envío de notificaciones por correo electrónico utilizando el protocolo SMTP.

El objetivo principal es demostrar la integración funcional entre:

- Lógica del videojuego
- Interfaz de usuario en Unity
- Generación dinámica de mensajes
- Envío real de correos electrónicos
- Manejo de respuestas del servidor SMTP

No se enfoca en la complejidad del juego, sino en la correcta comunicación entre sistemas.

---

## 🎮 Mecánica del Juego

El jugador debe hacer clic sobre un pájaro que aparece y se mueve continuamente a través de la pantalla.

Cada clic:

- Incrementa el puntaje.
- Representa un evento dentro del sistema del juego.

La partida tiene una duración limitada mediante un temporizador.

Al finalizar el tiempo, el sistema genera automáticamente una notificación por correo electrónico.

---

## 🚨 Evento que Dispara la Notificación

El envío del correo se ejecuta cuando ocurre el siguiente evento:

> ⏱️ **Fin de partida (cuando el temporizador llega a cero).**

Proceso:

1. Se detiene el juego.
2. Se calcula el puntaje final.
3. Se genera dinámicamente el mensaje.
4. Se envía el correo mediante SMTP.
5. Se muestra el resultado del envío en la interfaz.

---

## 📧 Flujo Básico de Envío SMTP

El sistema utiliza la clase `SimpleEmailSender`, basada en el código SMTP proporcionado.

Flujo de envío:

1. Validación del correo ingresado por el usuario.
2. Creación del objeto `MailMessage`.
3. Configuración del servidor SMTP (`smtp.gmail.com`).
4. Autenticación mediante credenciales.
5. Envío del correo usando conexión segura SSL.
6. Recepción de respuesta del servidor.

Configuración principal:

- Puerto: 587
- SSL habilitado
- Autenticación mediante NetworkCredential

---

## 🧠 Generación Dinámica del Mensaje

El correo enviado incluye información generada en tiempo real:

- Puntaje final obtenido
- Fecha y hora de la partida
- Mensaje automático generado desde Unity

Esto demuestra la integración directa entre la lógica del videojuego y el sistema de notificaciones.

---

## ✅ Manejo de Respuestas del Servidor

El envío del correo se encuentra dentro de un bloque `try/catch` que permite:

- Detectar errores de autenticación.
- Manejar correos inválidos.
- Capturar fallos de conexión.

El resultado se muestra visualmente dentro del juego:

- ✅ Correo enviado correctamente
- ❌ Error en el envío
- ❌ Formato de correo inválido

Esto permite al usuario comprender el estado completo del proceso.

---

## 🖥️ Interfaz de Usuario

La interfaz permite visualizar claramente el flujo del sistema:

- Campo para ingresar correo destino.
- Puntaje en tiempo real.
- Temporizador de partida.
- Mensajes de estado del envío SMTP.

---

## 📦 Requisitos Cumplidos

- ✔ Uso del código SMTP proporcionado
- ✔ Envío real de correo electrónico
- ✔ Generación dinámica del asunto y cuerpo
- ✔ Evento del juego conectado al envío
- ✔ Visualización del resultado del servidor

---

## 🎥 Video Demostración

El video incluido en el repositorio muestra:

1. Inicio del juego.
2. Incremento del puntaje haciendo clic en los pájaros.
3. Finalización automática de la partida.
4. Envío del correo electrónico.
5. Confirmación del envío exitoso.

---

## Juan David Goyeneche

Proyecto académico — Ingeniería Multimedia
