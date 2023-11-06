## 📃 Ajustes de perfil

### ¿Que puedo modificar?

El sistema de configuracion consta de varios componentes, para facilitar al usuario.

1. **Reestablecimiento de contraseña**: El restablecimiento de contraseñam es una característica que permite a los usuarios restablecer sus contraseñas si las olvidan.

    - **Acciones**: La clase `App\Actions\Fortify\ResetUserPassword` se encarga del restablecimiento de contraseña. Valida la nueva contraseña del usuario y actualiza la contraseña en su perfil.
    
    - **Reglas de Validación de Contraseña**: Las clases de acciones relacionadas con contraseñas utilizan la característica `App\Actions\Fortify\PasswordValidationRules`. Esto utiliza una regla de validación personalizada llamada `Laravel\Fortify\Rules\Password`. Se puede personalizar los requisitos de contraseña, como longitud, mayúsculas, números y caracteres especiales utilizando métodos específicos. Por defecto, se requieren contraseñas de al menos ocho caracteres.

2. **Autenticación de Dos Factores**: Jetstream (La plataforma de laravel por la que opte para el proyecto) incluye soporte para la autenticación de dos factores. Los usuarios pueden habilitar esta función, que les obliga a ingresar un token numérico de seis dígitos durante el proceso de autenticación. Fortify proporciona puntos finales y vistas para habilitar, confirmar y gestionar la autenticación de dos factores.

   - **Habilitar la Autenticación de Dos Factores**: Los usuarios tienen la opcion de habilitar la autenticación de dos factores. Si la solicitud tiene éxito, el usuario es redirigido de nuevo y una variable de sesión de estado se establece en `two-factor-authentication-enabled`.

   - **Confirmar la Autenticación de Dos Factores**: Después de habilitar la autenticación de dos factores, los usuarios deben "confirmar" su configuración proporcionando un código de autenticación de dos factores válido.

   - **Mostrar Códigos de Respaldo**: Se proporcionan a los usuarios códigos de respaldo que les permiten autenticarse si pierden acceso a su dispositivo móvil.

3. **Deshabilitar la Autenticación de Dos Factores**: Para deshabilitar la autenticación de dos factores, se realiza una solicitud DELETE a la ruta `/user/two-factor-authentication`, que desde el panel de ajustes de cuenta se hace dandole click al boton correspondiente. Esta operación requiere la confirmación de la contraseña.

4. **Sesiones de Navegador**: Los usuarios pueden ver y cerrar sesiones de navegador asociadas con su cuenta.

5. **Gestión de Perfil**: La clase `App\Actions\Fortify\UpdateUserProfileInformation` es responsable de validar la entrada del usuario y actualizar la información del perfil.

6. **Fotos de Perfil**: La funcionalidad de fotos de perfil es compatible con el trait `Laravel\Jetstream\HasProfilePhoto`. El método `updateProfilePhoto` es esencial para almacenar fotos de perfil y se invoca desde la clase `App\Actions\Fortify\UpdateUserProfileInformation`.

7. **Eliminación de la Cuenta**: Los usuarios pueden eliminar su cuenta. Cuando un usuario opta por eliminar su cuenta, se invoca la clase `App\Actions\Jetstream\DeleteUser`.