## 📃 Inicio de Sesión

### ¿Cómo funciona el inicio de sesión?

El sistema de inicio de sesión consta de varios componentes y configuraciones para facilitar la autenticación de usuarios.

1. **Vistas/Páginas**: La vista de inicio de sesión se muestra utilizando la plantilla `resources/js/Pages/Auth/Login.vue` de InertiaJS. Estas plantillas son responsables de representar el formulario de inicio de sesión y los elementos de la interfaz de usuario con los que los usuarios interactúan durante el proceso de inicio de sesión.

2. **Personalización de la Autenticación de Usuario**: 
La autenticacion se puede personalizar completamente. Esto se logra mediante el método `Fortify::authenticateUsing`, que permite validar las credenciales y devolver la instancia de usuario asociada a través de un cierre personalizado.
Aunque en este caso usamos las rutas ya creadas de Fortify.

---

### Fuentes

1. [https://jetstream.laravel.com/features/authentication.html](https://jetstream.laravel.com/features/authentication.html)
2. [https://laravel.com/docs/10.x/fortify#authentication](https://laravel.com/docs/10.x/fortify#authentication)