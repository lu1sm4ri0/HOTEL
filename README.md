[README.md](https://github.com/user-attachments/files/36721362/README.md)[Uploa# Hotel Jahdai — backend

Núcleo del sistema de gestión hotelera (Python 3.10+ y SQLite, sin dependencias externas).
Implementa las reglas de negocio del diseño: permisos por rol, turnos de administración,
bloqueo de datos tras la reserva, ciclo de vida de las reservas y auditoría inmutable.

## Estructura

```
hotel/
  schema.sql     # tablas, reglas de bloqueo (triggers) y auditoría inmutable
  db.py          # conexión e inicialización
  security.py    # hash de contraseñas PBKDF2
  services.py    # lógica de negocio (todas las operaciones)
  seed.py        # datos iniciales del diseño
tests/
  test_hotel.py  # pruebas de las reglas de negocio
```

## Uso rápido

```python
from datetime import datetime
from hotel.db import connect, init_db
from hotel import services as s
from hotel.seed import datos_iniciales

conn = connect("hotel.db")          # o connect() para memoria
init_db(conn)
datos_iniciales(conn, "contraseña-del-super")

super_admin = s.autenticar(conn, "yerfith.martinez@jahdai.com", "contraseña-del-super")
s.crear_usuario(conn, super_admin, nombres="Andrea", apellidos="Pérez", documento="1",
                correo="andrea@jahdai.com", rol="admin", password="clave-segura",
                turno_id=1)
```

## Reglas que hace cumplir el sistema

| Regla | Dónde |
|---|---|
| Solo el super administrador gestiona usuarios, roles, contraseñas, tarifas y estados de habitación | `services.py` |
| El administrador solo opera dentro de su turno; al terminar, no puede iniciar sesión ni operar | `en_turno`, `autenticar` |
| Un cliente con reserva confirmada no puede editarse | trigger `clientes_bloqueo_update` |
| Una reserva confirmada no cambia fechas, habitación, cliente, tarifa ni huéspedes | trigger `reservas_bloqueo_datos` |
| Solo son válidas las transiciones reservada → confirmada → en casa → finalizada, o anulada desde reservada/confirmada | trigger `reservas_transicion_valida` |
| Anular exige motivo; el administrador solo solicita, el super administrador anula | `anular_reserva`, `solicitar_anulacion` |
| Clientes con reservas no se eliminan | trigger `clientes_no_borrar_con_reservas` |
| La auditoría no se edita ni se borra | triggers `auditoria_no_editar` / `auditoria_no_borrar` |
| Cambios de tarifa solo afectan reservas nuevas (snapshot del total) | `tarifa_total` en `reservas` |
| Quitar un usuario lo desactiva; el historial se conserva | `quitar_usuario` |
| Sin cobro en línea: el pago se registra en recepción | fuera del alcance de este módulo |

## Pruebas

```
python3 -m unittest tests.test_hotel -v
```

## Pendiente
- Capa web (rutas y plantillas) según el diseño de Figma.
- Concurrencia: la verificación de solapamiento usa una transacción normal. Para varios
  usuarios simultáneos conviene `BEGIN IMMEDIATE` o un índice único de habitación por fecha.
- Pruebas de la capa web cuando exista.
ding README.md…]()
# HOTEL
