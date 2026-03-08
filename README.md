# 🚀 Actividad: ¡Calculadora de Días Vividos!

En esta actividad escribirás un programa que mostrará tu nombre, tu edad en años y... ¡calculará tu edad en días vividos! 🤯

Al final, tu programa mostrará algo parecido a esto en la pantalla:

```text
Mi nombre es: Joel Hernández
Mi edad es: 26
He vivido: 9490 días
```

## 🛠️ Lo que necesitas (Requisitos)

1. Intérprete de **JavaScript** instalado en tu computadora. Te recomendamos usar `Node.js`. Puedes verificar si lo tienes abriendo tu terminal y escribiendo:
   ```bash
   which node # Debería mostrar algo como /usr/local/bin/node o una ruta similar
   ```
2. Un editor de código para escribir tu código. Te recomendamos usar **Visual Studio Code**. Verifica si lo tienes con:
   ```bash
   which code # Debería mostrar algo como /usr/local/bin/code o una ruta similar
   ```
3. ¡Un cerebro humano funcional! 🧠

## 📝 Pasos a seguir

1. Dentro de tu carpeta dedicada a estas clases, crea una nueva carpeta llamada `practica_1_edad`.
2. Entra a esa nueva carpeta y crea un archivo llamado `index.js`. ¡Aquí vivirá tu código!
3. Crea una nueva variable mutable llamada `mi_nombre` que guardará tu nombre. Usaremos texto (un `string`) para esto. ¡No olvides las comillas!:
   ```javascript
   let mi_nombre = "Joel Hernández";
   ```
4. Ahora, crea una variable mutable llamada `mi_edad` que guardará tu edad en años. Como es un número (`number`), no lleva comillas:
   ```javascript
   let mi_edad = 26;
   ```
5. Crea una variable llamada `mis_dias` para guardar el total de días que has vivido. Recuerda que un año tiene 365 días y que puedes usar el asterisco `*` para multiplicar:
   ```javascript
   let mis_dias = mi_edad * 365;
   ```
6. ¡Vamos a mostrar tu nombre en la pantalla! Recuerda que puedes unir (concatenar) texto usando el símbolo de suma `+` y mostrarlo usando la función `console.log()`:
   ```javascript
   console.log("Mi nombre es: " + mi_nombre);
   ```
7. Haz lo mismo para mostrar tu edad. Puedes unir un texto (`string`) con un número (`number`) usando el mismo símbolo de suma `+`:
   ```javascript
   console.log("Mi edad es: " + mi_edad);
   ```
8. Finalmente, muestra cuántos días has vivido. ¡Asegúrate de dejar un espacio antes de la palabra "días" para que no quede todo pegado!:
   ```javascript
   console.log("He vivido: " + mis_dias + " días");
   ```
9. **¡Ejecuta tu programa!** Abre tu terminal, asegúrate de estar en la carpeta correcta y corre este comando:
   ```bash
   node index.js
   ```
   ¡Felicidades! 🎉 Has creado tu primera calculadora.

## 🌟 Programa completo

Si seguiste todos los pasos, tu archivo `index.js` debería verse así:

```javascript
let mi_nombre = "Joel Hernández";
let mi_edad = 26;
let mis_dias = mi_edad * 365;

console.log("Mi nombre es: " + mi_nombre);
console.log("Mi edad es: " + mi_edad);
console.log("He vivido: " + mis_dias + " días");
```