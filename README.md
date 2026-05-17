# Calculadora Web

## Descripción
Calculadora web que realiza operaciones básicas: suma, resta, multiplicación, división, porcentaje y cambio de signo. Soporta entrada por teclado físico y muestra el historial de la expresión en pantalla.

## Lenguaje
JavaScript (ES6) + HTML5 + CSS3

## Funciones
- `agregarDigito(digito)`: agrega un número a la expresión actual
- `agregarPunto()`: agrega punto decimal evitando duplicados
- `agregarOperador(op)`: agrega un operador (+, -, *, /) a la expresión
- `calcular()`: evalúa la expresión completa y muestra el resultado
- `limpiar()`: reinicia la calculadora a su estado inicial
- `toggleSigno()`: cambia el signo del número actual (positivo/negativo)
- `porcentaje()`: convierte el número actual a su equivalente en porcentaje

## Como ejecutar
Abrir el archivo `calculadora.html` en cualquier navegador web moderno.

También soporta entrada por teclado:
- `0-9` → dígitos
- `+ - * /` → operadores
- `Enter` o `=` → calcular
- `Escape` → limpiar
- `Backspace` → borrar último carácter

## Autor
Juan David — Ingeniería en Sistemas
