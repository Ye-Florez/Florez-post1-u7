# Laboratorio POST-1 — Unidad 7: Manejo de Pantalla y Teclado
---

## Objetivo

Implementar programas en lenguaje ensamblador x86 usando las interrupciones INT 21h y INT 10h para gestionar la salida de 
texto en pantalla, controlar la posición del cursor y aplicar atributos de color en modo texto.

---

## Herramientas utilizadas
 DOSBox      | 0.74 o superior 
 NASM        | Netwide Assembler (disponible en DOSBox) 
 Editor      | VS Code / Notepad++ 

---

## Descripción de Interrupciones

### INT 21h — Servicios DOS

| AH  | Función                     | Parámetros clave                         |
|-----|-----------------------------|------------------------------------------|
| 02h | Escribir carácter           | DL = código ASCII                        |
| 07h | Leer carácter sin eco       | Retorna en AL                            |
| 09h | Imprimir cadena             | DS:DX → cadena terminada en `$`          |
| 0Ah | Leer cadena con buffer      | DS:DX → buffer                           |
| 4Ch | Terminar proceso            | AL = código de retorno                   |


### INT 10h — Servicios de Video BIOS

| AH  | Función                     | Registros relevantes                                    |
|-----|-----------------------------|---------------------------------------------------------|
| 00h | Establecer modo de video    | AL = modo (03h = texto 80×25)                           |
| 02h | Posicionar cursor           | BH = página, DH = fila, DL = columna                    |
| 06h | Scroll / limpiar pantalla   | AL = líneas (0=todo), BH = atributo, CX/DX = región     |
| 09h | Escribir carácter con attr. | AL = char, BH = página, BL = atributo, CX = reps        |
| 0Eh | Escribir carácter TTY       | AL = char (avanza cursor automáticamente)               |


### Byte de Atributo (BL en AH=09h)

```
Bits 7-4: color de FONDO   |   Bits 3-0: color de TEXTO
```

| Valor | Color           | Valor | Color            |
|-------|-----------------|-------|------------------|
| 0h    | Negro           | 8h    | Gris oscuro      |
| 1h    | Azul            | 9h    | Azul claro       |
| 2h    | Verde           | Ah    | Verde brillante  |
| 4h    | Rojo            | Ch    | Rojo claro       |
| 6h    | Marrón          | Eh    | Amarillo         |
| 7h    | Blanco gris     | Fh    | Blanco brillante |


---

## Archivos del laboratorio

| Archivo     | Descripción                                                      |
|-------------|------------------------------------------------------------------|
| `post1.asm` | Impresión básica de 3 cadenas con INT 21h / AH=09h              |
| `post1b.asm`| Limpieza de pantalla, posicionamiento de cursor y escritura con color (INT 10h) |
| `post1c.asm`| Recorrido de cadena carácter a carácter en posición y color exactos |

---