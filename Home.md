
Vista de servicios facturados

Indicadores
Facturas totales (por periodo de tiempo)
Facturas sin entregar (por periodo de tiempo)
Facturas entregadas (por periodo de tiempo)
Clientes facturados (por periodo de tiempo)

Tareas

Base de Datos - Bayardo

Eliminar el idMaestro de la tabla Ubicacion - done
Hay que eliminar la tabla ZonaCliente - done
Cambiar el nombre de la tabla Zona a tabla Direccion - done
Añadir el idCliente a la tabla Direccion - done
Cambiar el campo nombre por direccion en la tabla Direccion - done
Cambiar el IdZonaCliente por el idDireccion en la tabla Factura - done
En DetalleFactura, añadir un campo bit para indicar que el servicio ha sido entregado - done
Generar nueva base de datos en base a estos cambios. BDServicioV2
Añadirle nuevos registros (5 por tabla)
Mandar el backup y el script

Procedimientos almacenados - Maria Luisa

-> Lectura de listado de Cliente(Nombre, Apellido), Factura (idFactura, Total), Direccion (direccion), Ubicacion (nombre) filtrado por mes y por semana
-> Lectura de Cliente(Nombre, Apellido, Telefono), Factura (idFactura, Total, Fecha), DetalleFactura (Cantidad), Servicio (Nombre, CostoBase), Direccion (direccion), Ubicacion (nombre) filtrado por factura, mes y semana [usar Inner joins]
-> Contar todas las facturas por periodo de tiempo
-> Contar las facturas sin entregar por periodo de tiempo
-> Contar las facturas entregadas por periodo de tiempo
-> Contar los clientes facturados por periodo de tiempo

CRUD MVC Web Application

-> Crear una vista para 