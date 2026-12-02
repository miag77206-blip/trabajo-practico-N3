# trabajo-practico-N3
Algoritmo Ejercicio1
    Definir V Como Entero
    Definir i, numero, posicion Como Entero
    Definir encontrado Como Logico
    Dimension V[10]
    Para i <- 1 Hasta 10 Hacer
        Escribir "Ingrese el numero ", i
        Leer V[i]
    FinPara
    Escribir "Ingrese el numero que desea buscar"
    Leer numero
    encontrado <- Falso
    posicion <- 0
    i <- 1
    Mientras i <= 10 Y encontrado = Falso Hacer
        Si V[i] = numero Entonces
            encontrado <- Verdadero
            posicion <- i
        FinSi
        i <- i + 1
    FinMientras
    Si encontrado Entonces
        Escribir "El numero se encuentra en la posicion ", posicion
    SiNo
        Escribir "El numero no se encuentra en el vector"
    FinSi
FinAlgoritmo




Algoritmo Ejercicio2
    Definir temperatura, promedio, suma Como Real
    Definir i Como Entero
    Definir dia Como Caracter
    Dimension temperatura[7]
    Dimension dia[7]
    dia[1] <- "Lunes"
    dia[2] <- "Martes"
    dia[3] <- "Miercoles"
    dia[4] <- "Jueves"
    dia[5] <- "Viernes"
    dia[6] <- "Sabado"
    dia[7] <- "Domingo"
    suma <- 0
    Para i <- 1 Hasta 7 Hacer
        Escribir "Ingrese la temperatura del ", dia[i]
        Leer temperatura[i]
        suma <- suma + temperatura[i]
    FinPara
    promedio <- suma / 7
    Escribir "Promedio semanal: ", promedio
    Para i <- 1 Hasta 7 Hacer
        Escribir dia[i], ": ", temperatura[i]
        Si temperatura[i] > promedio Entonces
            Escribir "Supero el promedio semanal"
        FinSi
    FinPara
FinAlgoritmo



Algoritmo Ejercicio3
    Definir A, B Como Entero
    Definir i Como Entero
    Dimension A[8]
    Dimension B[8]
    Para i <- 1 Hasta 8 Hacer
        Escribir "Ingrese el elemento ", i, " del vector A"
        Leer A[i]
    FinPara
    Para i <- 1 Hasta 8 Hacer
        B[i] <- A[9 - i]
    FinPara
    Escribir "Vector A"
    Para i <- 1 Hasta 8 Hacer
        Escribir A[i]
    FinPara
    Escribir "Vector B invertido"
    Para i <- 1 Hasta 8 Hacer
        Escribir B[i]
    FinPara
FinAlgoritmo










Algoritmo Ejercicio4
    Definir V, P, I Como Entero
    Definir i, cantidadP, cantidadI Como Entero
    Dimension V[10]
    Dimension P[10]
    Dimension I[10]
    cantidadP <- 0
    cantidadI <- 0
    Para i <- 1 Hasta 10 Hacer
        Escribir "Ingrese un numero entero positivo"
        Leer V[i]
        Si V[i] MOD 2 = 0 Entonces
            cantidadP <- cantidadP + 1
            P[cantidadP] <- V[i]
        SiNo
            cantidadI <- cantidadI + 1
            I[cantidadI] <- V[i]
        FinSi
    FinPara
    Escribir "Numeros pares"
    Para i <- 1 Hasta cantidadP Hacer
        Escribir P[i]
    FinPara
    Escribir "Cantidad de pares: ", cantidadP
    Escribir "Numeros impares"
    Para i <- 1 Hasta cantidadI Hacer
        Escribir I[i]
    FinPara
    Escribir "Cantidad de impares: ", cantidadI
FinAlgoritmo

Algoritmo Ejercicio5
    Definir N Como Caracter
    Definir G Como Real
    Definir i, posicionMax, posicionMin Como Entero
    Definir mayor, menor Como Real
    Dimension N[5]
    Dimension G[5]
    Para i <- 1 Hasta 5 Hacer
        Escribir "Ingrese el nombre del alumno ", i
        Leer N[i]
        Escribir "Ingrese el promedio final"
        Leer G[i]
    FinPara
    mayor <- G[1]
    menor <- G[1]
    posicionMax <- 1
    posicionMin <- 1
    Para i <- 2 Hasta 5 Hacer
        Si G[i] > mayor Entonces
            mayor <- G[i]
            posicionMax <- i
        FinSi
        Si G[i] < menor Entonces
            menor <- G[i]
            posicionMin <- i
        FinSi
    FinPara
    Escribir "Nota mas alta: ", mayor
    Escribir "Alumno: ", N[posicionMax]
    Escribir "Nota mas baja: ", menor
    Escribir "Alumno: ", N[posicionMin]
FinAlgoritmo



Algoritmo Ejercicio6
    Definir M Como Entero
    Definir i, j, sumaFila, sumaColumna, sumaTotal Como Entero
    Dimension M[3,3]
    sumaTotal <- 0
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir "Ingrese el elemento [", i, ",", j, "]"
            Leer M[i,j]
        FinPara
    FinPara
    Para i <- 1 Hasta 3 Hacer
        sumaFila <- 0
        Para j <- 1 Hasta 3 Hacer
            sumaFila <- sumaFila + M[i,j]
        FinPara
        Escribir "Suma de la fila ", i, ": ", sumaFila
    FinPara
    Para j <- 1 Hasta 3 Hacer
        sumaColumna <- 0
        Para i <- 1 Hasta 3 Hacer
            sumaColumna <- sumaColumna + M[i,j]
        FinPara
        Escribir "Suma de la columna ", j, ": ", sumaColumna
    FinPara
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            sumaTotal <- sumaTotal + M[i,j]
        FinPara
    FinPara
    Escribir "Suma total de la matriz: ", sumaTotal
FinAlgoritmo



Algoritmo Ejercicio7
    Definir M Como Entero
    Definir i, j, sumaDiagonal, positivos Como Entero
    Dimension M[4,4]
    sumaDiagonal <- 0
    positivos <- 0
    Para i <- 1 Hasta 4 Hacer
        Para j <- 1 Hasta 4 Hacer
            Escribir "Ingrese el elemento [", i, ",", j, "]"
            Leer M[i,j]
        FinPara
    FinPara
    Para i <- 1 Hasta 4 Hacer
        Para j <- 1 Hasta 4 Hacer
            Si i = j Entonces
                sumaDiagonal <- sumaDiagonal + M[i,j]
            SiNo
                Si M[i,j] > 0 Entonces
                    positivos <- positivos + 1
                FinSi
            FinSi
        FinPara
    FinPara

    Escribir "Suma de la diagonal principal: ", sumaDiagonal
    Escribir "Positivos fuera de la diagonal: ", positivos
FinAlgoritmo



Algoritmo Ejercicio8
    Definir ventas Como Real
    Definir i, j, mesMayor Como Entero
    Definir totalSucursal, totalMes, mayorVenta Como Real
    Dimension ventas[4,3]
    Para i <- 1 Hasta 4 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir "Ingrese las ventas de la sucursal ", i, " del mes ", j
            Leer ventas[i,j]
        FinPara
    FinPara
    Para i <- 1 Hasta 4 Hacer
        totalSucursal <- 0
        Para j <- 1 Hasta 3 Hacer
            totalSucursal <- totalSucursal + ventas[i,j]
        FinPara
        Escribir "Total de la sucursal ", i, ": $", totalSucursal
    FinPara
    mayorVenta <- -1
    mesMayor <- 1
    Para j <- 1 Hasta 3 Hacer
        totalMes <- 0
        Para i <- 1 Hasta 4 Hacer
            totalMes <- totalMes + ventas[i,j]
        FinPara
        Escribir "Total del mes ", j, ": $", totalMes
        Si totalMes > mayorVenta Entonces
            mayorVenta <- totalMes
            mesMayor <- j
        FinSi
    FinPara
    Escribir "El mes con mayor venta fue el mes ", mesMayor
    Escribir "Venta total: $", mayorVenta
FinAlgoritmo




Algoritmo Ejercicio9
    Definir M, T Como Entero
    Definir i, j Como Entero
    Dimension M[3,2]
    Dimension T[2,3]
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 2 Hacer
            Escribir "Ingrese el elemento [", i, ",", j, "]"
            Leer M[i,j]
        FinPara
    FinPara
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 2 Hacer
            T[j,i] <- M[i,j]
        FinPara
    FinPara
    Escribir "Matriz original"

    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 2 Hacer
            Escribir Sin Saltar M[i,j], " "
        FinPara
        Escribir ""
    FinPara
    Escribir "Matriz transpuesta"
    Para i <- 1 Hasta 2 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir Sin Saltar T[i,j], " "
        FinPara
        Escribir ""
    FinPara
FinAlgoritmo




Algoritmo Ejercicio10
    Definir A Como Real
    Definir promedio Como Real
    Definir i, j Como Entero
    Dimension A[5,3]
    Dimension promedio[5]
    Para i <- 1 Hasta 5 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir "Ingrese la nota del alumno ", i, " del trimestre ", j
            Leer A[i,j]
        FinPara
    FinPara

    Para i <- 1 Hasta 5 Hacer
        promedio[i] <- 0
        Para j <- 1 Hasta 3 Hacer
            promedio[i] <- promedio[i] + A[i,j]
        FinPara
        promedio[i] <- promedio[i] / 3
    FinPara
    Escribir "Alumno  Trimestre 1  Trimestre 2  Trimestre 3  Promedio  Estado"
    Para i <- 1 Hasta 5 Hacer
        Escribir i, "       ", A[i,1], "          ", A[i,2], "          ", A[i,3], "          ", promedio[i]
        Si promedio[i] >= 6 Entonces
            Escribir "Aprobado"
        SiNo
            Escribir "Desaprobado"
        FinSi
    FinPara
FinAlgoritmo
