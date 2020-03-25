## 1.- Iniciamos sesion 
```
//==========================================================
// Si ya estoy logueado puedo cambiar de sessión con
// firebase login --reauth
//==========================================================
```

```
firebase login
```

## 2.- Inicio de proyecto

```
firebase init
```

## 3.- sibir a producción o ejecutar localmente

### 3.1 - Subir a produccion

```
firebase deploy
```

### 3.2.1 - Compilar a nivel local 

```
cd function/
npm run build
```
### 3.2.2 - levantar servior a nivel local

```
firebase serve
```

### 3.2.3 - Estar pendientes de los cambio y compilar automáticamente

```
tsc --watch
```

## 4.- Subir a firebase

```
firebase deploy
```

## 5.- cierro sessión

```
firebase logout
```