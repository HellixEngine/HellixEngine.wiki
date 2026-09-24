# Subsistema de Entrada: `InputManager`

O `InputManager` é o subsistema responsável por consultar o estado de periféricos (teclado e Mouse), calcular variações de movimento (*mouse delta*), detetar transições de estado (`justPressed` / `justReleased`), detetar gestos de arrasto (*drag & drop*) e fornecer eixos direcionais virtuais.

## Formas de Acesso (Invocação)

O subsistema opera sob o padrão **Singleton** e pode ser acedido através do namespace completo do núcleo ou pelo alias simplificado da camada cliente.

- **Ponto de Acesso Principal:**
  - **Engine / Core:** `hellix::core::input::InputManager::getInstance()`
  - **Cliente:** `hlx::Input::getInstance()`

- **Aliases de Tipos e Enumeradores:**
  - **Teclas:** `hellix::core::input::Key` → `hlx::Key`
  - **Botões do Mouse:** `hellix::core::input::MouseButton` → `hlx::MouseCode`

## Consultas de Teclado

O mapeamento utiliza o `enum class Key`, com o prefixo interno `H_` (ex.: `H_SPACE`, `H_W`), exposto de forma idêntica através de `hlx::Key`.

### Estados Contínuos e Transições

- **`isKeyPressed(key)`**: retorna `true` enquanto a tecla estiver a ser mantida pressionada.

- **`isJustKeyPressed(key)`**: retorna `true` exclusivamente no *frame* da transição de estado, quando a tecla acaba de ser pressionada.

- **`isJustKeyReleased(key)`**: retorna `true` exclusivamente no *frame* em que a tecla é solta.

```cpp
auto& input = hlx::Input::getInstance();

// Ação contínua (ex.: movimentação)
if (input.isKeyPressed(hlx::Key::H_W)) {
    // moveForward();
}

// Ação de disparo único (ex.: saltar)
if (input.isJustKeyPressed(hlx::Key::H_SPACE)) {
    // jump();
}
```

## Atalhos e Vínculos de Ações (`KeyBind`)

O gestor suporta atalhos compostos com teclas modificadoras e o registo de nomes de ações personalizadas.

### Atalhos com Modificador

```cpp
// Deteta uma combinação (ex.: CTRL mantido + S recém-pressionado)
if (input.isShortcutJustPressed(hlx::Key::H_LCTRL, hlx::Key::H_S)) {
    saveGame();
}
```

### Registo de Ações Mapeadas

```cpp
// Registo no arranque ou no onAttach:
input.addBinding("Jump", { hlx::Key::H_SPACE });
input.addBinding("QuickSave", { hlx::Key::H_LCTRL, hlx::Key::H_F5 });

// Consulta no loop (onUpdate):
if (input.isActionJustPressed("Jump")) {
    playerJump();
}
```

## Consultas do Mouse

Existem duas formas equivalentes de consultar os botões do Mouse: através de chamadas genéricas, passando o enumerador (`MouseButton` / `MouseCode`), ou através de métodos explícitos para cada botão.

### 1. Consultas Genéricas com Enum (`MouseButton` / `MouseCode`)

São suportados os enumeradores `LEFT`, `RIGHT` e `MIDDLE`:

- **`isMouseDown(button)`**: retorna `true` enquanto o botão estiver a ser mantido pressionado.

- **`isMousePressed(button)`**: retorna `true` apenas no *frame* em que o botão é pressionado.

- **`isMouseReleased(button)`**: retorna `true` apenas no *frame* em que o botão é solto.

```cpp
// Usando o alias do cliente
if (input.isMousePressed(hlx::MouseCode::H_BUTTON_LEFT)) {
    shootWeapon();
}

if (input.isMouseDown(hlx::MouseCode::H_BUTTON_RIGHT)) {
    aimDownSights();
}
```

### 2. Consultas Específicas por Botão

São disponibilizados métodos de conveniência diretos, sem a necessidade de passar parâmetros:

| **Botão** | **Segurando (Held)** | **Recém-pressionado (Just Pressed)** | **Recém-solto (Just Released)** |
|---|---|---|---|
| **Esquerdo** | `isMouseLeftDown()` | `isMouseLeftPressed()` | `isMouseLeftReleased()` |
| **Direito** | `isMouseRightDown()` | `isMouseRightPressed()` | `isMouseRightReleased()` |
| **Meio / Scroll** | `isMouseMiddleDown()` | `isMouseMiddlePressed()` | `isMouseMiddleReleased()` |

## Mouse: Posição, Delta, Scroll e Drag

### Coordenadas e Deslocamento

- **`getMousePosition()`**: retorna as coordenadas `(X, Y)` atuais, em píxeis.

- **`getMouseDelta()`**: retorna a variação relativa do cursor ocorrida entre o *frame* anterior e o atual.

- **`getMouseWheel()`**: retorna a direção da roda do mouse (`-1`, `0` ou `1`).

### Deteção de Arrasto (*Drag & Drop*)

O `InputManager` calcula automaticamente se o botão esquerdo foi mantido pressionado enquanto o cursor se deslocou além de um limiar configurável:


#### As Principais funções do _Drag & Drop_ São:
- `setDragThreshold(float)` - _define a distância mínima em pixels necessária para considerar o clique como início de arrasto._  
- `isDraggingLeft()` - _retorna `True` se o Mouse for movimentado enquanto o botão esquerdo do Mouse estiver sendo mantido precionado._ 
- `getMouseDelta()` - _retorna `deltaX` e `deltaY` que é o deslocamento do mouse no frame atual nos eixos **x** e **y** referente ao **Drag & Drop**._  
- `getMouseDragDelta()` - _retorna `deltaX` e `deltaY` que é o deslocamento total nos eixos **x** e **y** referente ao **Drag & Drop**._  

#### Exemplo:
```cpp
input.setDragThreshold(6); // Sensibilidade de 6 píxeis

if (input.isDraggingLeft()) {
    auto [deltaX, deltaY] = input.getMouseDelta();
    orbitCamera(deltaX, deltaY);
}

if(input.isDraggingLeft()){
    auto [deltaX, deltaY]input.isDragginDragDelta();
    playerMove(deltaX,deltaY);
}

```

## Eixos Direcionais (1D e 2D)

O `InputManager` permite a conversão automática de teclas direcionais em valores vetoriais normalizados.

- **Eixos padrão (WASD + Setas):**

```cpp
// std::pair<float, float> com valores de -1.0f a 1.0f
auto [moveX, moveY] = input.getInputAxesF();
```

- **Eixo 1D personalizado:**

```cpp
float roll = input.getInputValueF(hlx::Key::H_Q, hlx::Key::H_E);
```

## Ciclo de Atualização

No caso de alteração direta ao código da Engine a chamada `update(GLFWwindow* windowHandle)` deve ser executada obrigatoriamente no início de cada iteração da `Application`, **após o processamento dos eventos do GLFW e antes da chamada de `onUpdate` das camadas (`Layers`)**.