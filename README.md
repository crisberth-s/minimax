# 🎮 Tres en Raya — Algoritmo Minimax

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white)
![License](https://img.shields.io/badge/Licencia-MIT-green)
![Status](https://img.shields.io/badge/Estado-Completo-brightgreen)
![IA](https://img.shields.io/badge/IA-Minimax%20%2B%20Alfa--Beta-purple)

Implementación del juego **Tres en Raya (Tic-Tac-Toe)** con un agente de Inteligencia Artificial basado en el algoritmo **Minimax con poda Alfa-Beta**. El agente siempre juega de forma óptima: nunca pierde.



---

## 📸 Vista previa

```
╔═══╦═══╦═══╗
║ X ║   ║ O ║
╠═══╬═══╬═══╣
║   ║ X ║   ║
╠═══╬═══╬═══╣
║ O ║   ║ X ║
╚═══╩═══╩═══╝
  → IA elige (1,0) → X gana
```

---

## ✨ Características

- ♟️ **IA invencible** — Minimax con poda Alfa-Beta garantiza juego óptimo
- 🖥️ **Interfaz gráfica** con Tkinter (colores, marcador, historial de movimientos)
- 4️⃣ **Modos de juego**: Humano vs IA, IA vs Humano, IA vs IA, Humano vs Humano
- 🏆 **Marcador acumulado** entre partidas
- ⚡ Tiempo de respuesta de la IA < 0.1 segundos por movimiento

---

## 🧠 Algoritmos implementados

### 5 métodos del framework de juegos

| Método | Descripción |
|--------|-------------|
| `player(board)` | Retorna el jugador con turno actual (X u O) |
| `actions(board)` | Retorna el conjunto de movimientos posibles `{(i,j), ...}` |
| `result(board, action)` | Retorna el tablero resultante de aplicar una acción |
| `terminal(board)` | `True` si el juego terminó (victoria o empate) |
| `utility(board)` | `+1` (X gana), `-1` (O gana), `0` (empate) |

### Minimax con poda Alfa-Beta

```
MAX busca maximizar  →  X
MIN busca minimizar  →  O

Complejidad sin poda : O(b^m)      = O(9!)
Complejidad con poda : O(b^(m/2))  ≈ O(9^4.5)
```

---

## 🚀 Instalación y uso

### Requisitos

- Python 3.8 o superior
- Tkinter (incluido por defecto en la mayoría de instalaciones de Python)

### Clonar el repositorio

```bash
git clone https://github.com/crisberth-s/minimax.git
cd tictactoe-minimax
```

### Ejecutar el juego

```bash
python tictactoe_minimax.py
```

> En Linux, si Tkinter no está instalado:
> ```bash
> sudo apt install python3-tk
> ```

---

## 📁 Estructura del proyecto

```
tictactoe-minimax/
│
├── tictactoe_minimax.py     # Código principal (lógica + interfaz gráfica)
├── README.md                # Este archivo
├── LICENSE                  # Licencia MIT
│
└── docs/
    └── TresEnRaya_Minimax.pdf   # Informe académico completo (LaTeX)
```

---

## 🔬 Lógica del algoritmo

```python
def minimax(board):
    if terminal(board):
        return None
    if player(board) == X:
        _, mejor_accion = max_value(board, -inf, +inf)
    else:
        _, mejor_accion = min_value(board, -inf, +inf)
    return mejor_accion

def max_value(board, alpha, beta):
    if terminal(board): return utility(board), None
    v, best = -inf, None
    for a in actions(board):
        val, _ = min_value(result(board, a), alpha, beta)
        if val > v: v, best = val, a
        alpha = max(alpha, v)
        if alpha >= beta: break   # Poda Beta
    return v, best
```

---

## 🎯 Modos de juego

| Modo | Tecla/Opción | Descripción |
|------|-------------|-------------|
| **Humano vs IA** | `HvSIA` | Tú juegas como X, la IA como O |
| **IA vs Humano** | `IAvH` | La IA comienza con X, tú defiendes |
| **IA vs IA** | `IAvIA` | Demostración automática — siempre empata |
| **Humano vs Humano** | `HvH` | Dos jugadores sin IA |

---

## 📊 Resultados de pruebas

| Escenario | Resultado esperado | ✅ |
|-----------|-------------------|---|
| IA detecta victoria inmediata | Juega el movimiento ganador | ✅ |
| IA bloquea victoria del oponente | Bloquea la amenaza | ✅ |
| IA vs IA (1000 partidas) | Siempre empate | ✅ |
| Humano juega perfecto | Empate (nunca pierde la IA) | ✅ |

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

---

## 👤 Autor

**Crisberth Aparicio Juli Yana**  
Ingeniería de Sistemas — UNAP  
GitHub: [@crisberth](https://github.com/crisberth-s)