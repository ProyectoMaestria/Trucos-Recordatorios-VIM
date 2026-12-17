# Trucos y Recordatorios de Vim

Notas rápidas de uso diario en Vim, más algunos comandos útiles que suelen aparecer en el mismo flujo de trabajo (logs, entornos virtuales de Python, debug).

---

## 1. Copiar y pegar en Vim

Vim tiene su propio portapapeles interno (registros). Los comandos básicos son:

| Comando | Qué hace                                      |
|---------|-----------------------------------------------|
| `v`     | Entrar en **modo visual** (selección carácter)|
| `V`     | Modo visual **línea completa**                |
| `y`     | **Copiar** (yank) lo seleccionado             |
| `yy`    | Copiar la **línea completa** donde está el cursor |
| `p`     | **Pegar** después del cursor                  |
| `P`     | Pegar **antes** del cursor                    |
| `d`     | **Cortar** lo seleccionado                    |
| `dd`    | Cortar la línea completa                      |
| `u`     | Deshacer                                      |
| `Ctrl+r`| Rehacer                                       |

### Flujo típico
1. `v` (o `V` para línea completa) → seleccionar el texto.
2. `y` → copiar.
3. Moverse a la posición destino.
4. `p` → pegar.

---

## 2. Salir de Vim

> Primero `Esc` (una o dos veces, para asegurarte de salir del modo insert/visual).

| Escribe       | Qué hace                                  |
|---------------|-------------------------------------------|
| `:wq` + Enter | **Guarda y sale**                         |
| `:x` + Enter  | Igual que `:wq` (más corto)               |
| `:q` + Enter  | Sale **solo si no hay cambios**           |
| `:q!` + Enter | **Sale descartando** los cambios          |
| `:w` + Enter  | Guarda sin salir                          |
| `ZZ`          | Guarda y sale (modo normal, sin `:`)      |
| `ZQ`          | Sale sin guardar (modo normal, sin `:`)   |

---

## 3. Comandos útiles del sistema (relacionados)

### Ver logs de Postfix en vivo
```bash
sudo journalctl -u postfix -f -n 200
```
- `-u postfix` → filtra por el servicio postfix
- `-f` → sigue el log en tiempo real (como `tail -f`)
- `-n 200` → muestra las últimas 200 líneas primero

---

## 4. Entornos virtuales de Python

### Crear un entorno virtual llamado `gusano`
```bash
python -m venv gusano
```

### Activar el entorno
- **Linux / macOS**
  ```bash
  source gusano/bin/activate
  ```
- **Windows (PowerShell)**
  ```powershell
  .\gusano\Scripts\Activate.ps1
  ```
- **Windows (CMD)**
  ```cmd
  gusano\Scripts\activate.bat
  ```

### Desactivar el entorno
```bash
deactivate
```

---

## 5. Prints de debug (plantilla Python)

Útil para depurar objetos e hilos (`threading.Event`, etc.):

```python
print(f"[DEBUG] ID del objeto gusano: {id(self)}")
print(f"[DEBUG] Estado de activacion: {self.activacion.is_set()}")
```

> `id(obj)` devuelve la dirección única del objeto en memoria → ideal para confirmar si dos referencias apuntan al **mismo** objeto o a copias distintas.

---

## 6. Atajos extra de Vim que valen la pena recordar

| Comando        | Qué hace                                       |
|----------------|------------------------------------------------|
| `i`            | Entrar en modo **insert** en el cursor         |
| `a`            | Insert después del cursor                      |
| `o`            | Nueva línea debajo + modo insert               |
| `O`            | Nueva línea arriba + modo insert               |
| `gg`           | Ir al **inicio** del archivo                   |
| `G`            | Ir al **final** del archivo                    |
| `:N` (ej `:42`)| Ir a la línea N                                |
| `/texto`       | Buscar "texto" hacia adelante                  |
| `?texto`       | Buscar "texto" hacia atrás                     |
| `n` / `N`      | Siguiente / anterior resultado de búsqueda     |
| `:%s/a/b/g`    | Reemplazar **todas** las `a` por `b`           |
| `:%s/a/b/gc`   | Reemplazar pidiendo **confirmación** cada vez  |
| `:set number`  | Mostrar números de línea                       |
| `:set nonumber`| Ocultar números de línea                       |
| `:help <tema>` | Ayuda sobre un tema                            |
