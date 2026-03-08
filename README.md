# Actividad - Días que he vivido en total

Escribirás un programa que muestre tu nombre, tu edad en años y tu edad en días vividos:

```
Mi nombre es: Joel Hernández
Mi edad es: 26
He vivido: 9490 días
```

## Requisitos

1. Intérprete de JavaScript instalado en tu máquina. Se recomienda usar `Node.js`. Puedes verificar si lo tienes instalado en tu terminal con el comando:
```bash
which node # Debería mostrar /usr/local/bin/node o similar
```
2. Un editor de texto / código. Se recomienda usar `Visual Studio Code`. Puedes verificar si lo tienes instalado en tu terminal con el comando:
```bash
which code # Debería mostrar /usr/local/bin/code o similar
```
3. Un cerebro humano 🧠

## Pasos

1. Dentro de tu carpeta dedicada a estas clases, crea una carpeta llamada `practica_1_edad`.
2. Dentro de la carpeta que ya creaste, crea un archivo llamado `index.js`
3. Crea una nueva variable mutable llamada `mi_nombre`, que como su nombre lo dice, guardará tu nombre. Usa una `string` para eso:
```js
let mi_nombre = "Joel Hernández";
```
4. Crea una nueva variable mutable llamada `mi_edad`, que como su nombre lo dice, guardará tu edad en años. Usa `number` para esto:
```js
let mi_edad = 26;
```
5. Crea una nueva variable mutable llamada `mis_dias`, que como su nombre lo dice, guardará el total de días que has vivido. Usa `number` para esto. Recuerda que el operador de multiplicación 'asterisco' `*` te permite multiplicar dos números: 
```js
let mis_dias = mi_edad * 365;
```
6. Ahora muestra tu nombre, recuerda que puedes concatenar (unir) `string` con `string` usando el operador suma `+` y mostrar información en la pantalla usando la función `console.log()`:
```js
console.log("Mi nombre es: " + mi_nombre);
```
7. Ahora muestra tu edad, recuerda que puedes concatenar (unir) `string` con `number` usando el operador suma `+` y mostrar información en la pantalla usando la función `console.log()`:
```js
console.log("Mi edad es: " + mi_edad);
```
8. Ahora muestra el número de días que has vivido, ecuerda que puedes concatenar (unir) `string` con `number` usando el operador suma `+` y mostrar información en la pantalla usando la función `console.log()`:
```js
console.log("He vivido: " + mis_dias + "días");
```
10. Ejecuta tu programa!
```bash
node index.js
```

## Programa completo

```js
let mi_nombre = "Joel Hernández";
let mi_edad = 26;
let mis_dias = mi_edad * 365;

console.log("Mi nombre es: " + mi_nombre);
console.log("Mi edad es: " + mi_edad);
console.log("He vivido: " + mis_dias + "días");
```