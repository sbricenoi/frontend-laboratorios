# 📱 Estructura del Frontend Angular - Sistema de Laboratorios

## ✅ COMPLETADO

### 1. Configuración Inicial ✅
- [x] Proyecto Angular 17 creado
- [x] Bootstrap 5 instalado y configurado
- [x] Bootstrap Icons instalado
- [x] Font Awesome instalado
- [x] angular.json configurado con estilos
- [x] Estilos globales (styles.scss) con variables CSS y tema médico

### 2. Estructura de Carpetas ✅
```
src/app/
├── core/
│   ├── guards/          (para auth.guard.ts, role.guard.ts)
│   └── services/        (para servicios core)
├── shared/
│   ├── models/          ✅ COMPLETADO
│   │   ├── usuario.model.ts
│   │   ├── laboratorio.model.ts
│   │   ├── cita.model.ts
│   │   ├── resultado.model.ts
│   └   └── api-response.model.ts
│   └── components/      (para componentes reutilizables)
├── features/
│   ├── auth/            (login, registro, recuperar-password)
│   ├── perfil/          (editar-perfil)
│   ├── laboratorios/    (listar, detalle laboratorios)
│   ├── citas/           (agendar, listar citas)
│   └── resultados/      (ver resultados)
└── layouts/
    └── main-layout/     (navbar, footer, sidebar)
```

### 3. Modelos TypeScript ✅
Todos los modelos están creados con interfaces TypeScript tipadas:
- Usuario (con LoginRequest, LoginResponse, RegistroRequest)
- Laboratorio (con TipoAnalisis, LaboratorioAnalisis)
- Cita (con CrearCitaRequest)
- Resultado
- ApiResponse<T> (genérico)

---

## ⏳ PENDIENTE

### 4. Servicios (Angular Services)

**Archivos a crear:**

#### 4.1 `core/services/auth.service.ts`
```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly STORAGE_KEY = 'currentUser';
  private currentUserSubject: BehaviorSubject<Usuario | null>;
  public currentUser: Observable<Usuario | null>;

  constructor() {
    const savedUser = localStorage.getItem(this.STORAGE_KEY);
    this.currentUserSubject = new BehaviorSubject<Usuario | null>(
      savedUser ? JSON.parse(savedUser) : null
    );
    this.currentUser = this.currentUserSubject.asObservable();
  }

  login(email: string, password: string): Observable<LoginResponse> {
    // Datos simulados - buscar en usuarios mockeados
  }

  register(request: RegistroRequest): Observable<Usuario> {
    // Guardar en LocalStorage
  }

  logout(): void {
    localStorage.removeItem(this.STORAGE_KEY);
    this.currentUserSubject.next(null);
  }

  get currentUserValue(): Usuario | null {
    return this.currentUserSubject.value;
  }

  isAuthenticated(): boolean {
    return this.currentUserValue !== null;
  }

  hasRole(roles: string[]): boolean {
    const user = this.currentUserValue;
    return user ? roles.includes(user.rol) : false;
  }
}
```

#### 4.2 `core/services/laboratorio.service.ts`
```typescript
@Injectable({ providedIn: 'root' })
export class LaboratorioService {
  private laboratorios: Laboratorio[] = []; // Datos mock

  constructor() {
    this.initMockData();
  }

  private initMockData(): void {
    // Cargar datos de ejemplo desde localStorage o crear nuevos
  }

  getLaboratorios(): Observable<Laboratorio[]> {
    return of(this.laboratorios);
  }

  getLaboratorioById(id: number): Observable<Laboratorio> {
    const lab = this.laboratorios.find(l => l.idLaboratorio === id);
    return lab ? of(lab) : throwError(() => new Error('Laboratorio no encontrado'));
  }

  // CRUD completo con LocalStorage
}
```

#### 4.3 `core/services/cita.service.ts`
- CRUD de citas con datos simulados
- Filtrar por paciente, laboratorio, estado

#### 4.4 `core/services/resultado.service.ts`
- CRUD de resultados con datos simulados

#### 4.5 `core/services/mock-data.service.ts`
- Generar datos de prueba (usuarios, laboratorios, análisis, citas)
- Poblar LocalStorage

---

### 5. Guards

#### 5.1 `core/guards/auth.guard.ts`
```typescript
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isAuthenticated()) {
    return true;
  }

  router.navigate(['/login']);
  return false;
};
```

#### 5.2 `core/guards/role.guard.ts`
- Validar roles específicos para rutas protegidas

---

### 6. Componentes (Páginas Obligatorias)

#### 6.1 `features/auth/login/` ✨ PRIORITARIO
**Características:**
- Formulario reactivo con validaciones
- Email (required, email format)
- Password (required, minLength: 6)
- Checkbox "Recordar sesión"
- Links a registro y recuperar contraseña
- Responsive design
- Mensajes de error amigables

#### 6.2 `features/auth/registro/` ✨ PRIORITARIO
**Características:**
- Formulario completo con:
  - Nombre, Apellido, Email, Teléfono
  - Password con validaciones (mínimo 4):
    1. Longitud mínima 8 caracteres
    2. Longitud máxima 20 caracteres
    3. Al menos 1 número
    4. Al menos 1 carácter especial
    5. Al menos 1 mayúscula
    6. Al menos 1 minúscula
  - Confirmar password
  - Selector de rol
  - Términos y condiciones
- Indicador visual de fortaleza de contraseña
- Validación en tiempo real

#### 6.3 `features/auth/recuperar-password/` ✨ PRIORITARIO
**Flujo:**
1. Ingresar email
2. Simular envío de código
3. Ingresar código de 6 dígitos
4. Nueva contraseña (con validaciones)
5. Confirmación exitosa

#### 6.4 `features/perfil/editar-perfil/` ✨ PRIORITARIO
**Secciones:**
- Información personal (nombre, apellido, teléfono)
- Cambiar contraseña
- Foto de perfil (opcional, simulado)

#### 6.5 `layouts/main-layout/` ✨ PRIORITARIO
**Componentes:**
- Navbar responsive con:
  - Logo y nombre del sistema
  - Menú de navegación (según rol)
  - Dropdown de usuario
  - Hamburger menu para móvil
- Footer con información

---

### 7. Componentes (Páginas Internas)

#### 7.1 Dashboard por Rol
- **Paciente:** Mis citas, resultados disponibles
- **Médico:** Pacientes, resultados pendientes
- **Laboratorista:** Citas del día, cargar resultados
- **Admin:** Estadísticas, gestión usuarios/laboratorios

#### 7.2 Gestión de Laboratorios
- Lista de laboratorios (cards responsive)
- Filtros y búsqueda
- Detalle de laboratorio
- Formulario crear/editar (solo admin)

#### 7.3 Gestión de Citas
- Calendario o lista de citas
- Formulario agendar cita
- Mis citas (filtros por estado)

#### 7.4 Gestión de Resultados
- Lista de resultados
- Ver detalle
- Descargar PDF (simulado)

---

### 8. Routing

**Archivo:** `app.routes.ts`

```typescript
export const routes: Routes = [
  // Rutas públicas
  { path: '', redirectTo: '/login', pathMatch: 'full' },
  { path: 'login', component: LoginComponent },
  { path: 'registro', component: RegistroComponent },
  { path: 'recuperar-password', component: RecuperarPasswordComponent },

  // Rutas protegidas
  {
    path: '',
    component: MainLayoutComponent,
    canActivate: [authGuard],
    children: [
      { path: 'dashboard', component: DashboardComponent },
      { path: 'perfil', component: EditarPerfilComponent },
      { path: 'laboratorios', component: ListaLaboratoriosComponent },
      { path: 'laboratorios/:id', component: DetalleLaboratorioComponent },
      { path: 'citas', component: ListaCitasComponent },
      { path: 'citas/nueva', component: NuevaCitaComponent },
      { path: 'resultados', component: ListaResultadosComponent },
      { path: 'resultados/:id', component: DetalleResultadoComponent },
    ]
  },

  // 404
  { path: '**', redirectTo: '/login' }
];
```

---

### 9. Validaciones Personalizadas

**Archivo:** `shared/validators/password.validator.ts`

```typescript
export class PasswordValidators {
  static strongPassword(): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
      if (!control.value) return null;

      const errors: ValidationErrors = {};
      
      if (control.value.length < 8) {
        errors['minLength'] = true;
      }
      if (control.value.length > 20) {
        errors['maxLength'] = true;
      }
      if (!/\d/.test(control.value)) {
        errors['hasNumber'] = true;
      }
      if (!/[!@#$%^&*(),.?":{}|<>]/.test(control.value)) {
        errors['hasSpecial'] = true;
      }
      if (!/[A-Z]/.test(control.value)) {
        errors['hasUpperCase'] = true;
      }
      if (!/[a-z]/.test(control.value)) {
        errors['hasLowerCase'] = true;
      }

      return Object.keys(errors).length > 0 ? errors : null;
    };
  }

  static matchPassword(passwordField: string): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
      const password = control.parent?.get(passwordField)?.value;
      const confirmPassword = control.value;
      
      return password === confirmPassword ? null : { passwordMismatch: true };
    };
  }
}
```

---

### 10. Responsive Design

**Breakpoints configurados en styles.scss:**
- Mobile: < 576px
- Tablet: 576px - 992px
- Desktop: > 992px

**Grid de 12 columnas** usando Bootstrap classes:
- `col-12 col-md-6 col-lg-4`
- `container-fluid` para full width
- `container` para contenido centrado

---

### 11. Dockerfile para Angular

**Archivo:** `frontend-laboratorios/Dockerfile`

```dockerfile
# Build stage
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/dist/frontend-laboratorios/browser /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**Archivo:** `frontend-laboratorios/nginx.conf`

```nginx
events {}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;

        location / {
            try_files $uri $uri/ /index.html;
        }
    }
}
```

---

### 12. Datos Mock

**Generar en `mock-data.service.ts`:**

```typescript
private generateLaboratorios(): Laboratorio[] {
  return [
    {
      idLaboratorio: 1,
      nombre: 'LabCorp Chile',
      direccion: 'Av. Providencia 1234, Santiago',
      telefono: '+56-2-2345-6789',
      email: 'contacto@labcorp.cl',
      especialidad: 'Hematología',
      activo: true
    },
    {
      idLaboratorio: 2,
      nombre: 'Clínica Alemana Laboratorios',
      direccion: 'Av. Vitacura 5951, Santiago',
      telefono: '+56-2-2210-1111',
      email: 'lab@alemana.cl',
      especialidad: 'Microbiología',
      activo: true
    },
    {
      idLaboratorio: 3,
      nombre: 'Megasalud Diagnóstico',
      direccion: 'Av. Apoquindo 4500, Las Condes',
      telefono: '+56-2-2654-3210',
      email: 'info@megasalud.cl',
      especialidad: 'Química Clínica',
      activo: true
    }
  ];
}
```

---

## 🎨 Diseño y Branding

### Paleta de Colores (ya en styles.scss)
- **Primary:** #0066cc (Azul médico)
- **Secondary:** #00a86b (Verde salud)
- **Accent:** #ff6b35 (Naranja para alertas)
- **Dark:** #1a1a2e
- **Light:** #f8f9fa

### Nombre del Sistema (sugerencia)
- **LabConnect**
- **MediLab Pro**
- **CliniLab Plus**
- **HealthLab System**

### Logo
- Usar Bootstrap Icons: `<i class="bi bi-hospital"></i>`
- O crear logo SVG personalizado

---

## 🚀 Comandos para Continuar

### Generar Componentes
```bash
cd frontend-laboratorios

# Componentes de Auth
ng g c features/auth/login
ng g c features/auth/registro
ng g c features/auth/recuperar-password

# Perfil
ng g c features/perfil/editar-perfil

# Layout
ng g c layouts/main-layout

# Dashboards
ng g c features/dashboard

# Laboratorios
ng g c features/laboratorios/lista-laboratorios
ng g c features/laboratorios/detalle-laboratorio

# Citas
ng g c features/citas/lista-citas
ng g c features/citas/nueva-cita

# Resultados
ng g c features/resultados/lista-resultados
```

### Generar Servicios
```bash
ng g s core/services/auth
ng g s core/services/laboratorio
ng g s core/services/cita
ng g s core/services/resultado
ng g s core/services/mock-data
```

### Generar Guards
```bash
ng g g core/guards/auth
ng g g core/guards/role
```

### Ejecutar Aplicación
```bash
npm start
# o
ng serve --open
```

---

## 📊 Progreso Estimado

- ✅ Configuración y estructura: 100%
- ✅ Modelos: 100%
- ⏳ Servicios: 0%
- ⏳ Guards: 0%
- ⏳ Componentes: 0%
- ⏳ Routing: 0%
- ⏳ Validaciones: 0%
- ⏳ Dockerfile: 0%

**Progreso total Fase 3:** ~20%

---

## 🎯 Próximos Pasos Inmediatos

1. Crear AuthService con datos mock
2. Crear LoginComponent
3. Crear RegistroComponent con validaciones de contraseña
4. Crear MainLayoutComponent con navbar
5. Configurar routing básico
6. Probar flujo de login

---

**Última actualización:** 22 de Noviembre, 2025

