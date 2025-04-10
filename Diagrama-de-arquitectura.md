![image](https://github.com/user-attachments/assets/8c14a0a9-a095-426c-917c-bb7a16751d30)


# Frontend

## tipsScreen
Componente encargado de mostrar una grilla con todas las propinas obtenidas por el mozo. Contiene también un dropdown capaz de ordenar los datos de distintas formas.

## useTips
Componente encargado de realizar las peticiones http hacia el controller de la api.

##tipModal
Componente encargado de enviar la propina al controller.

# Backend

## propinaController
Es el controlador para propinas, contiene el endpoint POST registrar una propina en la base de datos y el método GET para obtener las propinas recibidas.

## propinaService
Es el servicio encargado de procesar los datos obtenidos por el Controller y pasarle a la capa de Repository la tarea de registrar la propina en la base de datos u obtener las propinas del mozo.

## propinaRepository
Es la clase encargada de registrar en la base de datos la propina realizada y obtener las propinas del mozo.

# MySql
- Mozo: contiene información relacionada a un mozo.
- Propina: contiene la información de una propina registrada para un mozo.
- Mesa: contiene la información pertinente a una mesa de un local.
- Estado: contiene información del estado de una mesa. Las mismas pueden ser:
1. Disponible.
2. Reservada.
3. Ocupada.
4. Listo para ordenar.
5. Llamando mozo.
6. Limpieza
