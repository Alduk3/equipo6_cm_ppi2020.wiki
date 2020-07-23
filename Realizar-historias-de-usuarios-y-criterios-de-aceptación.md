# Historias de usuario

* Como tendero, quiere ver su inventario de negocio para poder gestionarlo (editar, agregar y borrar un producto de su local dentro de la aplicación móvil).

* Como tendero, quiere ver sus apuntes para poder acordarse de cosas puntuales sobre cierto evento que va a ocurrir (Proveedores que lo abastecen de productos o eventos de infraestructura o sanidad de su local).

* Como tendero, necesita registrarse para poder ser parte de la plataforma móvil.

* Como tendero, quiere ingresar a la plataforma móvil para poder ver sus datos dentro de ella.

* Como tendero, quiere tener una guía de uso para saber usar la plataforma móvil.

# Criterios de aceptación de las historias de usuario

## 1. "Como tendero, quiere ver su inventario de negocio para poder gestionarlo (editar, agregar y borrar un producto de su local dentro de la aplicación móvil)"

### Criterios de aceptación

* Visualizar cada artículo mediante una foto que el usuario toma en su dispositivo móvil o la sube desde su galería de fotos.

* Visualizar el precio de los artículos.

* Manejar las cantidades de cada producto gestionando (agregando y quitando cantidades).

## 2. "Como tendero, quiere ver sus apuntes para poder acordarse de cosas puntuales sobre cierto evento que va a ocurrir (Proveedores que lo abastecen de productos o eventos de infraestructura o sanidad de su local)"

### Criterios de aceptación

* Presentar un informe de los apuntes recientes del usuario al ingresar a la plataforma móvil si es que con anterioridad ingresó.

* Tomar nota de eventos que van a suceder (proveedores, abastecimiento de productos, visitas de infraestructura o sanidad a su local).

* Guardar los datos personales registrados por el usuario.

## 3. "Como tendero, necesita registrarse para poder ser parte de la plataforma móvil"

### Criterios de aceptación

* Registrar el nombre y la contraseña.

* Visualizar contraseña para mayor seguridad en caso tal de que quiere verla si está bien escrita antes de confirmar la cuenta.

* Guardar los datos de usuario y contraseña.
.
* Visualizar la contraseña con puntos.

## 4. "Como tendero, quiere ingresar a la plataforma móvil para poder ver sus datos dentro de ella"

### Criterios de aceptación

* Mostrar el nombre que el usuario eligió para registrarse.

* Visualizar los datos (productos que se están agotando y las nota o apuntes recientes) registrados en la aplicación.

* Dar soporte a la privacidad de usuarios.

## 5. "Como tendero, quiere tener una guía de uso para saber usar la plataforma móvil"

### Criterios de aceptación

* Mostrar texto resumido de la guía.

* Visualizar una pequeña guía rápida al entrar a la aplicación móvil por primera vez.

* Mostrar un mensaje diciendo si quiere leer la guía de uso.

# Pruebas de aceptación de los criterios de usuario

## 1. "Como tendero, quiere ver su inventario de negocio para poder gestionarlo (editar, agregar y borrar un producto de su local dentro de la aplicación móvil)"

### Escenario 1: Cuando el tendero ya tiene cuenta

**Dado** que el usuario posee su cuenta creada

**Y** validada en el sistema

**Cuando** ingrese al sistema lo deja entrar sin ningún problema

**Entonces** procede a ver su inventario que tiene en el sistema

**Y** precios que él ha ingresado con anterioridad

**Y** las cantidades de cada producto

**Y** fotos de cada uno de sus productos registrados


### Escenario 2: Cuando el tendero no tiene una cuenta

**Dado** que el usuario no posee una cuenta creada

**Y** no se ha validado dentro del sistema

**Cuándo** Ingrese al aplicativo tiene que registrarse primero

**Entonces** procede a crear un usuario con contraseña

**Y** se le guarda el usuario

**Y** la contraseña dentro del sistema

**Y** crea su inventario de negocio (fotos de sus productos, cantidades y precios)

## 2. "Como tendero, quiere ver sus apuntes para poder acordarse de cosas puntuales sobre cierto evento que va a ocurrir (Proveedores que lo abastecen de productos o eventos de infraestructura o sanidad de su local)"

### Escenario 1: Cuando el tendero tiene una cuenta

**Dado** que el usuario tiene una cuenta

**Y** se ha validado su ingreso dentro del sistema

**Cuándo** ingrese satisfactoriamente

**Entonces** procede a ver sus apuntes

**Y** puede editarlos

**Y** puede borrarlos si ya no son necesarios

**E** ingresa nuevos apuntes a la aplicación de eventos por venir (abastecimiento de productos, visitas acordadas para ver la infraestructura o sanidad de su local)


### Escenario 2: Cuando el tendero no tiene una cuenta

**Dado** que el usuario no se ha registrado

**Y** el sistema no lo reconoce

**Cuándo** ingrese con un usuario creado

**Entonces** aparece un apartado donde puede anotar sus apuntes

**E** ingresa nuevos apuntes a la aplicación de eventos por venir con relación a el abastecimiento de productos, visitas de infraestructura o sanidad de su local.

## 3. "Como tendero, necesita registrarme para poder ser parte de la plataforma móvil"


### Escenario 1: Cuando el tendero no tiene una cuenta registrada dentro del sistema


**Dado** que el usuario no ha creado su cuenta

**Y** no ha registrado su usuario

**Cuándo** cree su usuario

**Entonces** puede ingresar satisfactoriamente

**Y** disfrutar de las funciones del sistema


## 4. "Como tendero, quiere ingresar a la plataforma móvil para poder ver sus datos dentro de ella"


### Escenario 1: Cuando el tendero ha ingresado con anterioridad


**Dado** que el tendero ha ingresado al aplicativo móvil

**Y** previamente ingresó sus datos al aplicativo

**Cuándo** ingrese a la interfaz principal

**Entonces** aparece un icono para ver el perfil

**Y** se muestra toda la información del usuario actual

## 5. "Como tendero, quiere tener una guía de uso para saber usar la plataforma móvil"


### Escenario 1: cuando el tendero ha ingresado por primera vez

**Dado** que el cliente del sistema no tiene experiencia en uso de aplicativos móviles

**Y** es su primera vez dentro del sistema

**Cuándo** ingrese al aplicativo por primera vez

**Entonces** aparece una sencilla guía de uso

**Y** se da a conocer cada apartado del aplicativo


### Escenario 2: cuando el tendero ha ingresado por segunda vez o más

**Dado** que el cliente ya ha ingresado con anterioridad

**Y** tiene conocimientos del sistema

**Cuando** ingrese por segunda vez o más veces

**Entonces** se muestra en un apartado si quiere hacer la guía de su primera vez dentro del sistema de nuevo.



[Home](https://github.com/Alduk3/equipo6_cm_ppi2020/wiki)⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀[siguiente >](https://github.com/Alduk3/equipo6_cm_ppi2020/wiki/Hacer-mapa-de-historia-de-usuarios)