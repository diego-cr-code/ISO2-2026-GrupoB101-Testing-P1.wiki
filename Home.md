# Problema 1 – Aparcamiento

## Datos del proyecto

- Asignatura: Ingeniería del Software II.
- Curso: 2026/2027.
- Grupo: B101.

## Paso 1 – Implementación del programa

**Responsables: Pareja 1**

- Diego Calcerrada Romero.
- Javier Herreros Pinilla.
- Rubén Humanes de Paz.

Implementación de una aplicación Java mediante Maven para calcular el coste de una estancia en un aparcamiento.

[Código fuente](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/src/main)

**Estado: completado.**

## Paso 2 – Diseño de los casos de prueba

**Responsables: Pareja 2**

- Ernesto Morales Mora.
- Ainhoa Mendoza Ruiz.

Elaboración del documento teórico correspondiente a los diez apartados de ET.02.01.

[Documento teórico del P1](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/blob/develop/docs/ISO2-2026-GrupoB101-Testing-P1.pdf)

[Pull Request #3](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/pull/3)

**Estado: completado.**

## Paso 3 – Implementación y ejecución de las pruebas

**Responsables: Pareja 3**

- Fernando Gallego López (@FernandoGL05).
- Miguel Gómez-Carreño Rodríguez-Escalona (@Miguelyou16).

Implementación de las pruebas JUnit siguiendo los criterios Each Use, Pairwise, cobertura de decisiones y MC/DC.

Clases implementadas:

- EstanciaTest.java.
- AppP1Test.java.

Rama de trabajo: `hotfix/pruebas-p1`.

### Resultados

| Indicador | Resultado |
| --- | ---: |
| Pruebas ejecutadas | 122 |
| Pruebas superadas | 122 |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas | 0 |
| Tasa de éxito | 100 % |
| Cobertura de instrucciones | 98 % |
| Cobertura de ramas | 100 % |
| Cobertura de líneas | 97,83 % |
| Cobertura del dominio | 100 % |

### Código e informes

- [Pruebas JUnit](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/src/test)
- [Informe JaCoCo](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/docs/testing/jacoco)
- [Informe Surefire](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/docs/testing/surefire)
- [Pull Request #4](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/pull/4)

La ejecución de `mvn clean verify` ha finalizado con BUILD SUCCESS, superando el requisito mínimo del 80 % de cobertura.

**Estado: completado.**