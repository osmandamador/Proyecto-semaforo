# 🧮 Programa en C: Menú Interactivo de Verificación y Simulación de Semáforo

Este proyecto implementa un **programa en lenguaje C** que muestra un **menú de opciones interactivo** en consola.  
El usuario puede realizar diversas operaciones numéricas y simular el comportamiento de un semáforo, todo dentro de un mismo programa modular y fácil de entender.

---

## 🎯 Objetivo del Programa

El propósito de este ejercicio es **reforzar el uso de estructuras de control, funciones y bucles en C**, aplicando la estructura de un **menú interactivo**.  
Se busca que el usuario practique:

- El uso de `if`, `else if`, `switch` y `do-while`.
- El manejo de **entradas y salidas** mediante `scanf` y `printf`.
- La modularización del código usando **funciones separadas**.

---

## ⚙️ Requisitos del Sistema

Antes de ejecutar el programa, asegúrate de tener instalado:

- **Compilador C** → `gcc` (GNU Compiler Collection)  
- **Sistema operativo compatible:** Windows, Linux o macOS  
- **Editor de texto o IDE:** Visual Studio Code, Dev-C++, Code::Blocks, o cualquier entorno con soporte para C.

---

## 🧩 Funcionalidades Principales

El programa ofrece **cuatro opciones** dentro de un menú principal:

| Opción | Descripción |
|--------|--------------|
| **1** | Verificar si un número es positivo, negativo o cero |
| **2** | Verificar si un número es par o impar |
| **3** | Simular un semáforo con tres estados |
| **4** | Salir del programa |

Cada opción se ejecuta mediante una **función independiente**, lo cual mejora la legibilidad y reutilización del código.

---

## 💻 Código Fuente

```c
#include <stdio.h>

void verificarNumero();
void verificarParidad();
void simularSemaforo();

int main() {
    int opcion;
    do {
        printf("\n--- Men\u00fa de Opciones ---\n");
        printf("1. Verificar si un n\u00famero es positivo, negativo o cero\n");
        printf("2. Verificar si un n\u00famero es par o impar\n");
        printf("3. Simular un sem\u00e1foro\n");
        printf("4. Salir\n");
        printf("Seleccione una opci\u00f3n: ");
        scanf("%d", &opcion);

        switch (opcion) {
            case 1:
                verificarNumero();
                break;
            case 2:
                verificarParidad();
                break;
            case 3:
                simularSemaforo();
                break;
            case 4:
                printf("Saliendo del programa...\n");
                break;
            default:
                printf("Opci\u00f3n no v\u00e1lida. Intente de nuevo.\n");
        }
    } while (opcion != 4);
    
    return 0;
}

void verificarNumero() {
    int num;
    do {
        printf("\nIngrese un n\u00famero (0 para salir): ");
        scanf("%d", &num);
        if (num > 0) {
            printf("El n\u00famero es positivo.\n");
        } else if (num < 0) {
            printf("El n\u00famero es negativo.\n");
        }
    } while (num != 0);
}

void verificarParidad() {
    int num;
    do {
        printf("\nIngrese un n\u00famero (0 para salir): ");
        scanf("%d", &num);
        if (num != 0) {
            if (num % 2 == 0) {
                printf("El n\u00famero es par.\n");
            } else {
                printf("El n\u00famero es impar.\n");
            }
        }
    } while (num != 0);
}

void simularSemaforo() {
    int opcion;
    do {
        printf("\nIngrese un n\u00famero (1: Rojo, 2: Amarillo, 3: Verde, 0 para salir): ");
        scanf("%d", &opcion);
        switch (opcion) {
            case 1:
                printf("Sem\u00e1foro en Rojo: Detente.\n");
                break;
            case 2:
                printf("Sem\u00e1foro en Amarillo: Precauci\u00f3n.\n");
                break;
            case 3:
                printf("Sem\u00e1foro en Verde: Adelante.\n");
                break;
            case 0:
                printf("Saliendo del sem\u00e1foro...\n");
                break;
            default:
                printf("Opci\u00f3n no v\u00e1lida.\n");
        }
    } while (opcion != 0);
}
