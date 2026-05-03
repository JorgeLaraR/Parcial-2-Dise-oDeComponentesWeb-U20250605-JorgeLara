# PokéCards Market 
Aplicación web interactiva para explorar, visualizar y comprar cartas coleccionables de Pokémon usando la PokéAPI y PayPal Sandbox.

# Instrucciones de Ejecución

## paso 1: Abrir directamente
Abre el archivo `index.html` en tu navegador (Chrome o Firefox recomendado).

## paso 2: Servidor local
Luego visita: `http://localhost:8080`


# Configuración de PayPal Sandbox

## Paso 3 — Obtener tu Client ID
1. Ve a https://developer.paypal.com e inicia sesión
2. Ve a **Apps & Credentials** → selecciona o crea una app en modo **Sandbox**
3. Copia el **Client ID** (empieza con `AaK52...` o similar)

### Paso 4 — Configurar en la app
1. Abre `index.html` en el navegador
2. Verás un **banner amarillo** en la parte superior
3. Pega tu Client ID en el campo de texto
4. Haz clic en **"Guardar y recargar"** — la página se recargará con el SDK de PayPal activo

### Paso 5 — Cuentas Sandbox para pruebas
En developer.paypal.com → **Sandbox → Accounts**, encontrarás tus cuentas de prueba:

| Tipo | Uso |
|------|-----|
| **Business** | Es el vendedor (tu Client ID viene de aquí) |
| **Personal / Buyer** | Úsala para iniciar sesión en el popup de PayPal y aprobar el pago |

> En el popup de PayPal debes iniciar sesión con la cuenta **Personal (Buyer)**, no con la de Business.

### Credenciales de ejemplo (reemplaza con las tuyas del sandbox)

Buyer Email:    sb-XXXXXXX@personal.example.com
Buyer Password: test1234

Las credenciales exactas las encuentras en tu panel de Sandbox Accounts.




## Flujo de Pago

1. Haz clic en **🛒 Comprar** en cualquier carta
2. En el modal, haz clic en el botón amarillo de PayPal
3. Inicia sesión con tu cuenta **Buyer sandbox**
4. Aprueba el pago
5. La carta se **desbloquea automáticamente** 
6. Si cancelas o hay error, la carta permanece **bloqueada** 

> La validación usa `actions.order.get()` (estado `APPROVED`) en lugar de `capture()`,
> ya que el capture requiere un backend con credenciales server-side.
> Para sandbox, la aprobación del comprador es suficiente para validar el pago.




## Funcionalidades que hay

- ✅ 30 cartas cargadas dinámicamente desde PokéAPI
- ✅ Cada carta muestra: imagen oficial, nombre, tipo(s) y precio
- ✅ Botón de pago integrado con PayPal Sandbox SDK
- ✅ Validación del pago: desbloqueo solo si fue aprobado
- ✅ Mensaje de éxito con ID de orden PayPal
- ✅ Mensaje de error si el pago falla o se cancela
- ✅ Sección "Mis Cartas" con historial de compras
- ✅ Persistencia en localStorage (las compras se mantienen al recargar)
- ✅ Buscador por nombre de Pokémon
- ✅ Filtros por tipo y estado (adquirida/bloqueada)
- ✅ Diseño responsivo

---

## Tecnologias

- HTML5 / CSS3 / JavaScript Vanilla
- PokéAPI (https://pokeapi.co/) — datos de Pokémon
- PayPal JS SDK — pagos sandbox
- localStorage — persistencia del estado de compras


## Estructura del Proyecto

pokecards/
├── index.html    ← Aplicación completa (único archivo)
└── README.md     ← Este archivo


## Notas de Mantenimiento

Para **reiniciar las compras** (limpiar colección), abre la consola del navegador y ejecuta:
```js
localStorage.removeItem('poke_owned')
```

Para **cambiar el Client ID** de PayPal, ejecuta en consola y recarga:
```js
localStorage.removeItem('pp_client_id')
```
Esto hará que aparezca nuevamente el banner de configuración.


