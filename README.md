## Pasos para clonarme

```
git clone <URL_DEL_REPO>
cd <nombre-carpeta-repo>
```

## Cambiar a una branch local (ejemplo: "test")
Si la branch aun no existe en el repo:

```
git checkout -b test
```

Si la branch ya existe en el repo remoto y solo quiero moverme a ella:

```
git checkout test
```

## Subir los cambios a GitHub

```
git add .
git commit -m "mensaje descriptivo del cambio"
git push -u origin test
```

## Crear la Pull Request

1. Ir al repo en GitHub.
2. Debería aparecer un aviso para crear la PR desde la branch "test" recién subida (o ir a la pestaña "Pull requests" > "New pull request").
3. Elegir como base la branch principal (ej. main) y comparar con "test".
4. Completar título y descripción, y crear la PR.