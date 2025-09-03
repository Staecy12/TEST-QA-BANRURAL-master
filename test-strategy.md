Errores encontrados y soluciones aplicadas:


1. Número aleatorio incorrecto: 
    - Error: Generaba un número decimal entre 0 y 10.
    <let randomNumber = Math.random() * 10;>
    - Solución: Genera un número entero entre 1 y 100
    <let randomNumber = Math.floor(Math.random() * 100) + 1;>

2. Intentos configurados tiene 5 en lugar de 10.
    - Error:
    <const ATTEMPS = 5;>
    - Solución: 
    <const ATTEMPTS = 10;>

3. Selector mal escrito.
    - Error:
    <const lowOrHi = document.querySelector('lowOrHi');>
    - Solución: 
    <const lowOrHi = document.querySelector('.lowOrHi');>

4. Los mensajes de victorio y derrota invertidos.
   - Error: El Código mostraba.
    <“!!!Pérdistes!!!” cuando el jugador acertaba.>
    <“Felicitaciones!” cuando agotaba intentos.>
    - Solución: Se corrigió
    <Victoria - mensaje verde "Felicitaciones! adivinaste el número!".>
    <Derrota - mensaje rojo "!!!Pérdistes!!!".>

5. Eventos mal escritos.
    - Error:
    <guessSubmit.addeventListener('click', checkGuess);>
    - Solución: 
    <guessSubmit.addEventListener('click', checkGuess);>

6. Comparación incorrecta del valor que se ingresa.
    - Error:
    <let userGuess = guessField.value;
    if(userGuess === randomNumber) { ... }>
    - Solución: 
    <let userGuess = Number(guessField.value);>

7. Validación de número enteros faltante
    - Error: No incrementaba los intestos si el usuario ingresa valores no válidos.
    - Solución: 
    <if (!Number.isInteger(userGuess) || userGuess < 1 || userGuess > 100) {
    alert("Por favor ingrese un número entero entre 1 y 100");
    guessField.value = '';
    guessField.focus();
    return;}>

8. Reinicio del número aleatorio incorrecto.
    - Error: Devuelve siempre 1.
    <randomNumber = Math.floor(Math.random()) + 1;>
    - Solución: 
    <randomNumber = Math.floor(Math.random() * 100) + 1;>