# Referência de Códigos: `KeyCodes` e `MouseCodes`

Esta página serve como tabela de consulta para todos os identificadores de teclas e botões de Mouse suportados pela **HellixEngine**.

---

## 📌 Convenções e Aliases

Todos os códigos utilizam o prefixo obrigatório **`H_`**. Podem ser utilizados através do namespace completo do núcleo ou via alias simplificado do cliente:

* **Teclado:** `hellix::core::input::Key::H_*` ou `hlx::Key::H_*`
* **Mouse:** `hellix::core::input::MouseButton::H_*` ou `hlx::MouseCode::H_*`

---

## ⌨️ Códigos de Teclado (`Key`)

### Letras (A – Z)

| Enumerador (`Key`) | Equivalente GLFW | Descrição |
| --- | --- | --- |
| `H_A` até `H_Z` | `GLFW_KEY_A` até `GLFW_KEY_Z` | Letras do alfabeto de A a Z |

### Números Superiores (Linha Principal)

| Enumerador (`Key`) | Equivalente GLFW | Descrição |
| --- | --- | --- |
| `H_N0` | `GLFW_KEY_0` | Número 0 |
| `H_N1` | `GLFW_KEY_1` | Número 1 |
| `H_N2` | `GLFW_KEY_2` | Número 2 |
| `H_N3` | `GLFW_KEY_3` | Número 3 |
| `H_N4` | `GLFW_KEY_4` | Número 4 |
| `H_N5` | `GLFW_KEY_5` | Número 5 |
| `H_N6` | `GLFW_KEY_6` | Número 6 |
| `H_N7` | `GLFW_KEY_7` | Número 7 |
| `H_N8` | `GLFW_KEY_8` | Número 8 |
| `H_N9` | `GLFW_KEY_9` | Número 9 |

### Teclado Numérico (*Numpad*)

| Enumerador (`Key`) | Equivalente GLFW | Descrição |
| --- | --- | --- |
| `H_KP_0` até `H_KP_9` | `GLFW_KEY_KP_0` até `GLFW_KEY_KP_9` | Números 0 a 9 do teclado numérico |
| `H_KP_PERIOD` | `GLFW_KEY_KP_DECIMAL` | Ponto decimal / vírgula |
| `H_KP_PLUS` | `GLFW_KEY_KP_ADD` | Operador soma (`+`) |
| `H_KP_MINUS` | `GLFW_KEY_KP_SUBTRACT` | Operador subtração (`-`) |
| `H_KP_MULTIPLY` | `GLFW_KEY_KP_MULTIPLY` | Operador multiplicação (`*`) |
| `H_KP_DIVIDE` | `GLFW_KEY_KP_DIVIDE` | Operador divisão (`/`) |
| `H_KP_ENTER` | `GLFW_KEY_KP_ENTER` | Enter do teclado numérico |

### Teclas de Navegação e Edição

| Enumerador (`Key`) | Equivalente GLFW | Descrição |
| --- | --- | --- |
| `H_UP` | `GLFW_KEY_UP` | Seta para Cima |
| `H_DOWN` | `GLFW_KEY_DOWN` | Seta para Baixo |
| `H_LEFT` | `GLFW_KEY_LEFT` | Seta para a Esquerda |
| `H_RIGHT` | `GLFW_KEY_RIGHT` | Seta para a Direita |
| `H_INSERT` | `GLFW_KEY_INSERT` | Tecla Insert |
| `H_DELETE` | `GLFW_KEY_DELETE` | Tecla Delete |
| `H_HOME` | `GLFW_KEY_HOME` | Tecla Home |
| `H_END` | `GLFW_KEY_END` | Tecla End |
| `H_PAGEUP` | `GLFW_KEY_PAGE_UP` | Avançar Página (Page Up) |
| `H_PAGEDOWN` | `GLFW_KEY_PAGE_DOWN` | Recuar Página (Page Down) |

### Teclas Modificadoras e de Sistema

| Enumerador (`Key`) | Equivalente GLFW | Descrição |
| --- | --- | --- |
| `H_LCTRL` | `GLFW_KEY_LEFT_CONTROL` | Control Esquerdo |
| `H_RCTRL` | `GLFW_KEY_RIGHT_CONTROL` | Control Direito |
| `H_LSHIFT` | `GLFW_KEY_LEFT_SHIFT` | Shift Esquerdo |
| `H_RSHIFT` | `GLFW_KEY_RIGHT_SHIFT` | Shift Direito |
| `H_LALT` | `GLFW_KEY_LEFT_ALT` | Alt Esquerdo |
| `H_RALT` | `GLFW_KEY_RIGHT_ALT` | Alt Direito (Alt Gr) |
| `H_LGUI` | `GLFW_KEY_LEFT_SUPER` | Tecla Super / Windows Esquerda |
| `H_RGUI` | `GLFW_KEY_RIGHT_SUPER` | Tecla Super / Windows Direita |
| `H_CAPSLOCK` | `GLFW_KEY_CAPS_LOCK` | Bloqueio de Maiúsculas |
| `H_SCROLLLOCK` | `GLFW_KEY_SCROLL_LOCK` | Bloqueio de Rolagem |
| `H_NUMLOCKCLEAR` | `GLFW_KEY_NUM_LOCK` | Bloqueio do Teclado Numérico |
| `H_PRINTSCREEN` | `GLFW_KEY_PRINT_SCREEN` | Captura de ecrã |
| `H_PAUSE` | `GLFW_KEY_PAUSE` | Pausa de execução |

### Pontuação e Símbolos

| Enumerador (`Key`) | Equivalente GLFW | Descrição |
| --- | --- | --- |
| `H_SPACE` | `GLFW_KEY_SPACE` | Barra de espaço |
| `H_RETURN` | `GLFW_KEY_ENTER` | Enter / Retorno principal |
| `H_ESCAPE` | `GLFW_KEY_ESCAPE` | Esc |
| `H_BACKSPACE` | `GLFW_KEY_BACKSPACE` | Retrocesso |
| `H_TAB` | `GLFW_KEY_TAB` | Tabulação |
| `H_MINUS` | `GLFW_KEY_MINUS` | Hífen / Traço (`-`) |
| `H_EQUALS` | `GLFW_KEY_EQUAL` | Igual (`=`) |
| `H_LEFTBRACKET` | `GLFW_KEY_LEFT_BRACKET` | Abre parênteses reto (`[`) |
| `H_RIGHTBRACKET` | `GLFW_KEY_RIGHT_BRACKET` | Fecha parênteses reto (`]`) |
| `H_BACKSLASH` | `GLFW_KEY_BACKSLASH` | Barra invertida (`\`) |
| `H_SEMICOLON` | `GLFW_KEY_SEMICOLON` | Ponto e vírgula (`;`) |
| `H_APOSTROPHE` | `GLFW_KEY_APOSTROPHE` | Apóstrofo / Aspas simples (`'`) |
| `H_GRAVE` | `GLFW_KEY_GRAVE_ACCENT` | Acento grave / Crase (```) |
| `H_COMMA` | `GLFW_KEY_COMMA` | Vírgula (`,`) |
| `H_PERIOD` | `GLFW_KEY_PERIOD` | Ponto (`.`) |
| `H_SLASH` | `GLFW_KEY_SLASH` | Barra (`/`) |

### Teclas de Função (F1 – F24)

| Enumerador (`Key`) | Equivalente GLFW | Descrição |
| --- | --- | --- |
| `H_F1` até `H_F12` | `GLFW_KEY_F1` até `GLFW_KEY_F12` | Linha padrão de teclas de função |
| `H_F13` até `H_F24` | `GLFW_KEY_F13` até `GLFW_KEY_F24` | Teclas de função estendidas |

### Especiais

| Enumerador (`Key`) | Equivalente GLFW | Descrição |
| --- | --- | --- |
| `H_UNKNOWN` | `GLFW_KEY_UNKNOWN` | Tecla não identificada ou não suportada |

---

## 🖱️ Códigos do Mouse(`MouseButton` / `MouseCode`)

| Enumerador (`MouseCode`) | Equivalente GLFW | Descrição |
| --- | --- | --- |
| `H_BUTTON_LEFT` | `GLFW_MOUSE_BUTTON_LEFT` | Botão Principal / Esquerdo (Alias de `H_BUTTON_1`) |
| `H_BUTTON_RIGHT` | `GLFW_MOUSE_BUTTON_RIGHT` | Botão Secundário / Direito (Alias de `H_BUTTON_2`) |
| `H_BUTTON_MIDDLE` | `GLFW_MOUSE_BUTTON_MIDDLE` | Botão do Meio / Clique do Scroll (Alias de `H_BUTTON_3`) |
| `H_BUTTON_1` | `GLFW_MOUSE_BUTTON_1` | Botão 1 do Mouse |
| `H_BUTTON_2` | `GLFW_MOUSE_BUTTON_2` | Botão 2 do Mouse |
| `H_BUTTON_3` | `GLFW_MOUSE_BUTTON_3` | Botão 3 do Mouse|
| `H_BUTTON_4` | `GLFW_MOUSE_BUTTON_4` | Botão adicional 4 (Comum para avançar no browser) |
| `H_BUTTON_5` | `GLFW_MOUSE_BUTTON_5` | Botão adicional 5 (Comum para retroceder no browser) |
| `H_BUTTON_6` | `GLFW_MOUSE_BUTTON_6` | Botão adicional lateral 6 |
| `H_BUTTON_7` | `GLFW_MOUSE_BUTTON_7` | Botão adicional lateral 7 |
| `H_BUTTON_8` | `GLFW_MOUSE_BUTTON_8` | Botão adicional lateral 8 |