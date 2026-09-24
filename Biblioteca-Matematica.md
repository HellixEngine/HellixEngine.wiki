
# Biblioteca Matemática: `hellix::math`

O módulo de matemática da **HellixEngine** é uma biblioteca de álgebra linear de baixo nível, concebida para fornecer tipos vetoriais e matriciais sem overhead, garantindo alinhamento contíguo de memória e total interoperabilidade com o pipeline do OpenGL e sombreadores GLSL.

  

## 📌 Convenções de Nomenclatura e Namespaces

-   **Namespace Interno (Core):** `hellix::math`
    
      
    
-   **Namespace de Cliente:** `hlx::math` ou tipos expostos diretamente em `hlx::`
    
      
    
-   **Aliases Disponíveis:**
    
      
    -   Vetores 2D: `hlx::Vec2` (`float`), `hlx::Vec2i` (`int`), `hlx::Vec2u` (`unsigned int`)
        
          
        
    -   Vetores 3D: `hlx::Vec3` (`float`), `hlx::Vec3i` (`int`), `hlx::Vec3u` (`unsigned int`)
        
          
        
    -   Vetores 4D: `hlx::Vec4` (`float`), `hlx::Vec4i` (`int`), `hlx::Vec4u` (`unsigned int`)
        
          
        
    -   Matriz 4x4: `hlx::Mat4`
        
          
        

## 📐 Vetores (`Vec2`, `Vec3`, `Vec4`)

Todos os vetores são implementados como templates sobre estruturas de dados contíguas com membros públicos (`x`, `y`, `z`, `w`), permitindo acesso direto por ponteiro.

  

### Construtores e Inicialização

C++

```
// Vetor 2D
hlx::Vec2 a(10.0f, 20.0f);
hlx::Vec2 b(5.0f); // Preenche x e y com 5.0f

// Expansão e Swizzle
hlx::Vec3 pos(a, 1.0f);     // Constrói Vec3 a partir de Vec2 + z
hlx::Vec4 color(pos, 1.0f);   // Constrói Vec4 a partir de Vec3 + w
hlx::Vec2 subXY = color.xy(); // Extrai componentes x e y

```

### Operadores Aritméticos

Suporte completo para operações elemento a elemento e operações escalares:

  

C++

```
hlx::Vec3 v1(1.0f, 2.0f, 3.0f);
hlx::Vec3 v2(4.0f, 5.0f, 6.0f);

hlx::Vec3 soma   = v1 + v2;
hlx::Vec3 mult   = v1 * 2.0f;
hlx::Vec3 div    = v2 / 2.0f;
hlx::Vec3 inverso = -v1;

```

### Métodos e Operações Geométricas

**Método**

**Assinatura**

**Descrição**

`length()`

`float length() const`

Retorna a magnitude euclidiana do vetor.

`lengthSquared()`

`constexpr T lengthSquared() const`

Retorna o quadrado da magnitude (evita `sqrt`, ideal para comparações).

`normalized()`

`Vector normalized() const`

Retorna uma cópia unitária do vetor.

`dot(a, b)`

`static constexpr T dot(a, b)`

Calcula o produto escalar entre dois vetores.

`cross(a, b)`

`static constexpr Vector3 cross(a, b)`

Calcula o produto vetorial (exclusivo para `Vec3`).

`distance(a, b)`

`static float distance(a, b)`

Calcula a distância euclidiana entre dois pontos.

`distanceSquared(a, b)`

`static constexpr T distanceSquared(a, b)`

Retorna o quadrado da distância entre dois pontos.

C++

```
hlx::Vec3 normal = hlx::Vec3::cross(v1, v2).normalized();
float dist = hlx::Vec3::distance(pontoA, pontoB);

```

## 🗖 Matrizes: `Mat4` (OpenGL Interop)

A estrutura `Mat4` representa uma matriz $4 \times 4$ disposta estritamente em **Column-Major Order** (4 colunas contendo 4 floats cada, totalizando 16 floats contíguos de 64 bytes).

  

### Acesso a Dados para o OpenGL

A função `valuePtr()` expõe diretamente o endereço de memória para carregar uniformes no pipeline sem duplicação de dados:

  

C++

```
hlx::Mat4 transform = hlx::Mat4::identity();

// Envio para sombreador OpenGL
glUniformMatrix4fv(location, 1, GL_FALSE, transform.valuePtr());

```

### Transformações Espaciais

Todas as transformações operam cumulativamente sobre a matriz fornecida:

  

C++

```
// 1. Matriz Identidade
hlx::Mat4 model = hlx::Mat4::identity();

// 2. Translação
model = hlx::Mat4::translate(model, hlx::Vec3(100.0f, 50.0f, 0.0f));

// 3. Rotação (ângulo em radianos)
model = hlx::Mat4::rotate(model, hlx::math::toRadians(45.0f), hlx::Vec3(0.0f, 0.0f, 1.0f));

// 4. Escala
model = hlx::Mat4::scale(model, hlx::Vec3(2.0f, 2.0f, 1.0f));

```

### Matrizes de Projeção

-   **Ortográfica (2D / UI):**
    
      
    
    C++
    
    ```
    // left, right, bottom, top, near, far
    hlx::Mat4 orthoProj = hlx::Mat4::ortho(0.0f, 1280.0f, 720.0f, 0.0f, -1.0f, 1.0f);
    
    ```
    
-   **Perspetiva (Câmara 3D):**
    
      
    
    C++
    
    ```
    // fovY (radianos), aspect ratio (w/h), near, far
    hlx::Mat4 persProj = hlx::Mat4::perspective(
        hlx::math::toRadians(60.0f),
        16.0f / 9.0f,
        0.1f,
        1000.0f
    );
    
    ```
    

## 🛠️ Funções Utilitárias e Constantes (`math.hpp`)

O cabeçalho agregador disponibiliza constantes e funções matemáticas de suporte:

  

### Constantes

-   `hlx::math::PI` ($3.14159265\dots$)
    
      
    
-   `hlx::math::TWO_PI` ($6.28318530\dots$)
    
      
    
-   `hlx::math::HALF_PI` ($1.57079632\dots$)
    
      
    
-   `hlx::math::DEG_TO_RAD` / `hlx::math::RAD_TO_DEG`
    
      
    

### Utilitários

-   **Conversões Angulares:**
    
      
    
    C++
    
    ```
    float rad = hlx::math::toRadians(90.0f);
    float deg = hlx::math::toDegrees(rad);
    
    ```
    
-   **Limitação de Intervalo:**
    
      
    
    C++
    
    ```
    float clampedSpeed = hlx::math::clamp(currentSpeed, 0.0f, 100.0f);
    
    ```
    
-   **Interpolação Linear (`lerp`):**
    
    Suportada para escalares e para os tipos `Vec2`, `Vec3` e `Vec4`:
    
      
    
    C++
    
    ```
    hlx::Vec3 smoothPos = hlx::math::lerp(posInicial, posFinal, 0.1f);
    
    ```
    
-   **Comparação com Tolerância:**
    
    C++
    
    ```
    if (hlx::math::approximately(valorA, valorB, 1e-5f)) {
        // Valores considerados idênticos
    }
    
    ```