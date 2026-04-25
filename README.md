# 🔐 Python Port Scanner (Mini Nmap - Básico)

Script en Python para escaneo de puertos TCP con detección básica de servicios (HTTP y FTP).
Proyecto enfocado en aprendizaje de ciberseguridad, automatización y networking.

---

## 🚀 Características

* Escaneo de múltiples puertos
* Detección de puertos abiertos
* Banner grabbing básico:

  * HTTP (puerto 80)
  * FTP (puerto 21)
* Manejo de errores (timeouts, excepciones)
* Resumen final

---

## 🧠 Tecnologías

* Python 3
* socket

---

## ▶️ Uso

```bash
python port_check.py
```

Ejemplo:

```text
Ingresa la IP o dominio: google.com
Ingresa puertos separados por coma: 21,22,80,443
```

---

## 📸 Capturas

### 🔹 Ejecución del script

![Ejecución](screenshots/run.png)

---

### 🔹 Detección de servicio HTTP

![HTTP Banner](screenshots/http_banner.png)

---

### 🔹 Resumen de resultados

![Resumen](screenshots/summary.png)

---

## 📄 Ejemplo de salida

```text
Escaneando google.com...

[+] Puerto 80 ABIERTO en google.com
HTTP:
HTTP/1.1 301 Moved Permanently

Resumen:
Puerto 80 abierto
Puerto 443 abierto
```

---

## ⚠️ Consideraciones

* Un puerto abierto ≠ servicio funcional
* Algunos resultados pueden variar (CDN, firewalls)
* HTTPS (443) requiere SSL/TLS para análisis completo

---

## 🎯 Objetivo

Proyecto educativo para:

* Pentesting básico
* Automatización
* Networking con Python

---

## 🔥 Mejoras futuras

* Escaneo de rangos (1–1000)
* Multithreading
* Soporte HTTPS (SSL)
* Exportar resultados

---

## 👨‍💻 Autor

Carlos Pinto

---

## 📜 Licencia

Uso educativo

