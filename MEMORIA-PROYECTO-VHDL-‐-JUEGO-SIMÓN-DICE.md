

<div align="center">
  <img src="https://github.com/user-attachments/assets/f6b5f64d-e5cb-4dfa-86b7-0aefc389fa4c" alt="image" width="200px">
</div>

# ENTIDADES
## Entidad _controlador de nivel_ 
La máquina de estados tiene 5 estados que representan los niveles (1 al 5), y avanza o se reinicia según las señales de entrada. 
Los pines de entrada o salida son los siguientes:
### _controlador de nivel_ - entradas

- **`exito_error`**: Indica si se debe avanzar al siguiente nivel (`'1'`) o reiniciar el nivel (`'0'`).
- **`reset`**: Reinicia la máquina a su estado inicial.

### _controlador de nivel_ - salidas
- **`nivel_actual`**: Indica el nivel actual (`'1'` al `'5'`).
- **`avance_nivel`**: Señal de salida que se activa cuando se avanza de nivel (`'1'`) avanza o no avanza (`'0'`).
- **`reinicio_nivel`**: Señal de salida que se activa cuando se reinicia el nivel debido a un error .

