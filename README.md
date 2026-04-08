# 💼 HMO Finanzas – Sistema de Gestión de Ingresos y Gastos

Aplicación web desarrollada en Django que permite gestionar ingresos y gastos asociados a clientes, utilizando base de datos relacional (SQLite) y operaciones CRUD completas.

Este proyecto forma parte del desarrollo del **ABP7 (Django + ORM)** y está enfocado en su aplicación real para servicios contables de **HMO Consultores**.

---

## 🎯 Objetivo

Desarrollar un sistema web funcional que permita:

- Registrar ingresos y gastos
- Asociar movimientos a clientes
- Visualizar información financiera básica
- Aplicar operaciones CRUD completas
- Utilizar ORM de Django con persistencia en base de datos

---

## ⚙️ Tecnologías utilizadas

- Python 3.x
- Django
- SQLite
- HTML (Templates Django)

---

## 📁 Estructura del proyecto

hmo_project/
│
├── hmo_project/ # Configuración global del proyecto
├── finanzas/ # Aplicación principal (lógica del negocio)
│ ├── models.py # Modelos ORM
│ ├── views.py # Lógica de vistas
│ ├── urls.py # Rutas de la app
│ ├── templates/ # Templates HTML
│
├── db.sqlite3 # Base de datos
└── manage.py # Comando principal Django


---

## 🧩 Modelos principales

### Cliente
- nombre
- email

### Movimiento
- cliente (relación FK)
- tipo (Ingreso / Gasto)
- monto
- descripción
- fecha

---

## 🔄 Funcionalidades (CRUD)

- ✅ Crear movimientos (ingresos/gastos)
- ✅ Listar movimientos
- ✅ Eliminar registros
- ⚠️ Edición (mejora futura)

---

## 📊 Lógica financiera

El sistema calcula automáticamente:

- Total ingresos
- Total gastos
- Balance (Ingresos - Gastos)

---

## 🚀 Instalación y ejecución

### 1. Clonar repositorio
```bash
git clone https://github.com/TU-USUARIO/TU-REPO.git
cd TU-REPO

2. Crear entorno virtual
python -m venv venv
venv\Scripts\activate   # Windows
3. Instalar dependencias
pip install django
4. Migraciones
python manage.py makemigrations
python manage.py migrate
5. Crear superusuario
python manage.py createsuperuser
6. Ejecutar servidor
python manage.py runserver
🔐 Panel de administración

Accede a:

http://127.0.0.1:8000/admin/

Permite:

Crear clientes
Registrar movimientos
Gestionar datos directamente

📸 Evidencia del sistema
Captura listado de movimientos
Captura creación de registros
Panel admin funcionando
VER DETALLE EN PDF ADJUNTO: Entrega ABP7_hmo

Aprendizajes aplicados
Uso de ORM Django
Relación entre modelos
Migraciones y persistencia
Arquitectura MVT (Model - View - Template)
Integración backend + frontend
💼 Aplicación real (HMO Consultores)

Este sistema puede evolucionar a:

ERP contable básico
Control financiero de clientes
