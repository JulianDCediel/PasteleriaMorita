# Pastelería Morita, tienda en línea y panel administrativo

Aplicación web hecha en Django para una pastelería, con una parte para los clientes (catálogo, carrito y pago en línea) y otra para el personal (productos, pedidos, empleados y finanzas). Fue mi primer proyecto completo de comercio electrónico y es la base sobre la que después construí la versión con microservicios de mi proyecto de grado.

## Qué hace

Para los clientes la página muestra el catálogo de productos con sus presentaciones y precios, deja registrarse con dirección (departamento y municipio), agregar productos al carrito y pagar con Mercado Pago. Cuando el pago se aprueba, el sistema crea el pedido, genera la factura en PDF y se la envía al cliente por correo. Desde su cuenta el cliente puede ver el historial de pedidos y calificar los productos que compró, y si olvida la contraseña la recupera con un enlace que le llega al correo.

Para el personal hay un inicio de sesión aparte, con un menú para administradores y otro para empleados. El administrador maneja los empleados, los productos, las categorías y las presentaciones con sus precios, revisa los pedidos y tiene un módulo de finanzas con gráficas de ventas y un informe financiero que se descarga en PDF. Los empleados ven y atienden los pedidos.

## Tecnologías

| Parte | Herramientas |
|---|---|
| Backend | Python 3.12, Django 5.2 |
| Base de datos | PostgreSQL (psycopg2) |
| Pagos | Mercado Pago (SDK de Python) |
| PDF y gráficas | xhtml2pdf, Matplotlib |
| Frontend | HTML, CSS y JavaScript con plantillas de Django |
| Despliegue | Gunicorn y WhiteNoise (configurado para Render) |

## Estructura

Cada módulo es una app de Django.

```
sistema_pasteleria_morita/   configuración del proyecto (settings, urls)
web_principal, web_productos, nosotros   páginas públicas de la tienda
credenciales_clientes, cuenta            registro, inicio de sesión y cuenta del cliente
carrito                                  carrito, pago con Mercado Pago y factura
historial_pedidos                        pedidos del cliente y reseñas
recuperacion_clave                       recuperación de contraseña por correo
login, menu_administracion, menu_empleados   acceso y menús del personal
gestion_empleados, gestion_productos, gestion_categorias, gestion_presentacion
gestion_pedidos, gestion_finanzas        pedidos, gráficas e informe financiero
```

## Cómo ejecutarlo

Necesitas Python 3.12 y PostgreSQL.

```bash
git clone https://github.com/JulianDCediel/PasteleriaMorita.git
cd PasteleriaMorita
python -m venv .venv
.venv\Scripts\activate        # en Linux o Mac: source .venv/bin/activate
pip install -r requirements.txt
```

Crea una base de datos vacía en PostgreSQL, copia `.env.example` como `.env` y llena los datos de la base de datos, el correo y Mercado Pago. Después aplica las migraciones y arranca el servidor.

```bash
python manage.py migrate
python manage.py runserver
```

La tienda queda en http://127.0.0.1:8000 y el acceso del personal en http://127.0.0.1:8000/loginEmp.

El personal no entra con un superusuario de Django sino con un empleado de tipo "admin" o "empleado", así que el primer administrador se crea desde la consola de Django (`python manage.py shell`).

```python
from django.contrib.auth.hashers import make_password
from gestion_empleados.models import Persona, Empleado, TipoUsuario

admin, _ = TipoUsuario.objects.get_or_create(tipo="admin")
TipoUsuario.objects.get_or_create(tipo="empleado")
persona = Persona.objects.create(nombre="Admin", primer_apellido="Principal", correo="admin@correo.com")
Empleado.objects.create(persona=persona, contraseña=make_password("cambia-esta-clave"), tipo_usuario=admin)
```

Con ese correo y esa contraseña ya puedes entrar al panel y crear el resto de empleados desde ahí.

Para probar pagos usa las credenciales de prueba de Mercado Pago y, si el sitio corre en tu computador, deja `BASE_URL=http://127.0.0.1:8000` para que Mercado Pago sepa a dónde volver después del pago.

## Autor

Julián Cediel, Tecnólogo en Sistematización de Datos de la Universidad Distrital Francisco José de Caldas. [LinkedIn](https://www.linkedin.com/in/julianced/)
