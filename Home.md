<html>
<body>
<!--StartFragment--><h2><span>Paso 3 – Implementación y ejecución de las pruebas</span></h2><h3><span>Responsables: Pareja 3</span></h3><ul><li><p><span>Fernando Gallego López (@FernandoGL05).</span></p></li><li><p><span>Miguel Gómez-Carreño Rodríguez-Escalona (@Miguelyou16).</span></p></li></ul><h3><span>Trabajo realizado</span></h3><p><span>Implementación mediante JUnit de los casos de prueba diseñados por la Pareja 2, correspondientes a los siguientes criterios:</span></p><ul><li><p><span>Each Use.</span></p></li><li><p><span>Pairwise.</span></p></li><li><p><span>Cobertura de decisiones.</span></p></li><li><p><span>Cobertura MC/DC.</span></p></li></ul><p><span>Se han implementado las clases </span><code><span>EstanciaTest.java</span></code><span> y </span><code><span>AppP1Test.java</span></code><span>, manteniendo el código de producción original.</span></p><p><span>Rama de trabajo: </span><code><span>hotfix/pruebas-p1</span></code><span>.</span></p><h3><span>Resultados de las pruebas</span></h3>
Indicador | Resultado
-- | --
Pruebas ejecutadas | 122
Pruebas superadas | 122
Fallos | 0
Errores | 0
Pruebas omitidas | 0
Tasa de éxito | 100 %
Cobertura de instrucciones | 98 %
Cobertura de ramas | 100 %
Cobertura de líneas | 97,83 %
Cobertura del dominio | 100 %

<h3><span>Código e informes</span></h3><ul><li><p><a href="https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/src/test"><span>Código de las pruebas JUnit</span></a></p></li><li><p><a href="https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/docs/testing/jacoco"><span>Informe JaCoCo</span></a></p></li><li><p><a href="https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/docs/testing/surefire"><span>Informe Surefire</span></a></p></li></ul><h3><span>Verificación</span></h3><p><span>La ejecución de </span><code><span>mvn clean verify</span></code><span> ha finalizado correctamente (BUILD SUCCESS). Se ha superado el requisito mínimo de cobertura del 80 %, incluyendo los métodos críticos de la lógica de negocio.</span></p><p><strong><span>Estado: completado.</span></strong></p><!--EndFragment-->
</body>
</html>## Paso 3 – Implementación y ejecución de las pruebas

### Responsables: Pareja 3

- Fernando Gallego López (@FernandoGL05).
- Miguel Gómez-Carreño Rodríguez-Escalona (@Miguelyou16).

### Trabajo realizado

Implementación mediante JUnit de los casos de prueba diseñados por la Pareja 2, correspondientes a los siguientes criterios:

- Each Use.
- Pairwise.
- Cobertura de decisiones.
- Cobertura MC/DC.

Se han implementado las clases `EstanciaTest.java` y `AppP1Test.java`, manteniendo el código de producción original.

Rama de trabajo: `hotfix/pruebas-p1`.

### Resultados de las pruebas

| Indicador | Resultado |
|---|---:|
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

- [[Código de las pruebas JUnit](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/src/test)](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/src/test)
- [[Informe JaCoCo](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/docs/testing/jacoco)](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/docs/testing/jacoco)
- [[Informe Surefire](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/docs/testing/surefire)](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/tree/develop/docs/testing/surefire)

### Verificación

La ejecución de `mvn clean verify` ha finalizado correctamente (BUILD SUCCESS). Se ha superado el requisito mínimo de cobertura del 80 %, incluyendo los métodos críticos de la lógica de negocio.

**Estado: completado.**