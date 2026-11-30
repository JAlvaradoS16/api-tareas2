# Laboratorio de integración continua

<!-- Al terminar, este archivo va al repositorio como docs/diagnostico-ci.md (guía de laboratorio del Tema 3, Parte 3). -->

> **Cómo completar esta plantilla**
>
> Cada texto que está entre los signos **menor que** y **mayor que** se reemplaza por lo que se pide,
> incluidos los dos signos. El resto queda como está.
>
> | Signo | Nombre |
> |:---:|---|
> | `<` | menor que |
> | `>` | mayor que |
>
> Ejemplo, con `mi-usuario` en lugar del usuario de GitHub:
>
> | En la plantilla | Ya completado |
> |---|---|
> | `https://github.com/<usuario>/api-tareas/tree/lab-ci` | `https://github.com/mi-usuario/api-tareas/tree/lab-ci` |
>
> En la vista previa, algunos de esos textos no se muestran, porque se leen como código HTML. En el editor
> siempre se ven.

## 1. Enlaces

| Qué | Enlace |
|---|---|
| Repositorio en el tag `lab-ci` | https://github.com/JAlvaradoS16/api-tareas2 |
| Pull request que el check bloqueó (prueba rota a propósito) | https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46322585563/job/141533925154 |
|                                                             | https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46342902227/job/141598448079                                                                                      |
|                                                             | https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46344284022/job/141602859984?pr=7                                                                                                                                                                           |

## 2. Diagnóstico de los tres pipelines rotos

### Caso 1

**Síntoma** (el paso que falló primero y su mensaje, copiado del log como texto):

```text
Run bash scripts/pruebas.sh
/opt/hostedtoolcache/Python/3.12.16/x64/bin/python: No module named pytest
Error: Process completed with exit code 1.
```

**Causa:** El pipeline no tiene las dependencias de python, se estaba llamando el file incorrecto de requirements 
**Corrección:** 
· Commit: https://github.com/JAlvaradoS16/api-tareas2/pull/4
**Prevención:** No hacer cambio al pipeline al mismo tiempo que cambios adicionales al codigo 

### Caso 2

**Síntoma** (el paso que falló primero y su mensaje, copiado del log como texto):

```text
CI
No files were found with the provided path: reporte/. No artifacts will be uploaded.
```

**Causa:** En el ci.yml se tenia el path incorrecto para reportes 

**Corrección:** Se actualizo al path correcto  · Commit: https://github.com/JAlvaradoS16/api-tareas2/pull/6


**Prevención:** Validar dependencia al inicio del pipeline 

### Caso 3

**Síntoma** (el paso que falló primero y su mensaje, copiado del log como texto):

```text
=========================== short test summary info ============================
ERROR tests/test_datos_ejemplo.py::test_carga_las_tareas_de_ejemplo - FileNotFoundError: [Errno 2] No such file or directory: '/home/runner/work/api-tareas2/api-tareas2/tests/datos/tareas_ejemplo.json'
=============================== 1 error in 0.15s ===============================
```

**Causa:** en el gitignore, se estan excluyendo todos los archivos.json
![alt text](image.png)


**Corrección:** Se elimino la exlcusion de archivos en jason del archivo  · Commit: https://github.com/JAlvaradoS16/api-tareas2/pull/7



**Prevención:** Se valida con un has local antes de subir los archivo 

## 3. Uso de IA
Se uso ia para recrear el caso que, ya lo habia hecho en otro repo pero el codigo del pipeline ya habia cambiado mucho y recree el ambiente de nuevo hasta el punto que habia llegado antes 
