# Clinical - Sistema de Gestión Clínica

Sistema completo de gestión clínica desarrollado con Laravel (API) y Angular (Frontend).

## 🏗️ Arquitectura del Proyecto

```
clinical/
├── api-clinica/          # Backend Laravel API
├── admin_clinica/        # Frontend Angular
└── README.md
```

## 🚀 Tecnologías Utilizadas

### Backend (Laravel API)
- **Laravel 9.x**
- **PHP 8.0+**
- **JWT Authentication** (tymon/jwt-auth)
- **Laravel Sanctum**
- **MySQL Database**

### Frontend (Angular)
- **Angular 16.x**
- **TypeScript**
- **Bootstrap 5**
- **Angular Material**
- **RxJS**

## 📋 Características

### Backend API
- ✅ Autenticación JWT
- ✅ Registro de usuarios
- ✅ Login/Logout
- ✅ Middleware de autenticación
- ✅ CORS configurado
- ✅ Validación de datos

### Frontend Angular
- ✅ Dashboard administrativo
- ✅ Gestión de doctores
- ✅ Gestión de pacientes
- ✅ Gestión de citas
- ✅ Sistema de facturación
- ✅ Gestión de departamentos
- ✅ Calendario de citas
- ✅ Sistema de autenticación

## 🛠️ Instalación y Configuración

### Prerrequisitos
- PHP 8.0+
- Composer
- Node.js 16+
- MySQL
- Angular CLI

### Backend (Laravel API)

1. **Navegar al directorio del backend:**
   ```bash
   cd api-clinica
   ```

2. **Instalar dependencias:**
   ```bash
   composer install
   ```

3. **Configurar variables de entorno:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Configurar base de datos en `.env`:**
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=clinical_db
   DB_USERNAME=tu_usuario
   DB_PASSWORD=tu_password
   ```

5. **Ejecutar migraciones:**
   ```bash
   php artisan migrate
   ```

6. **Iniciar servidor:**
   ```bash
   php artisan serve
   ```

### Frontend (Angular)

1. **Navegar al directorio del frontend:**
   ```bash
   cd admin_clinica
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Iniciar servidor de desarrollo:**
   ```bash
   ng serve
   ```

## 🔧 Configuración de JWT

El proyecto utiliza JWT para autenticación. Asegúrate de configurar la clave JWT:

```bash
php artisan jwt:secret
```

## 📡 Endpoints de la API

### Autenticación
- `POST /api/auth/register` - Registro de usuarios
- `POST /api/auth/login` - Login de usuarios
- `POST /api/auth/logout` - Logout de usuarios

## 🌐 URLs de Acceso

- **Backend API:** http://localhost:8000
- **Frontend Angular:** http://localhost:4200

## 📝 Notas de Desarrollo

- El frontend está configurado para comunicarse con la API en `http://localhost:8000`
- Asegúrate de que ambos servidores estén ejecutándose simultáneamente
- El CORS está configurado para permitir peticiones desde el frontend

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## 👥 Autores

- **Salomé Gallego** - *Desarrollo inicial* - [@sgallegoa11](https://github.com/sgallegoa11)

## 📞 Contacto

- Email: sgallegoa11@gmail.com
- GitHub: [@sgallegoa11](https://github.com/sgallegoa11)
