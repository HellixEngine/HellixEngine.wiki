# Carregamento e Manipulação de Imagens: STB

A **HellixEngine** utiliza as bibliotecas _header-only_ da STB (`stb_image` e `stb_image_write`) para decodificar e exportar ficheiros de imagem (PNG, JPG, BMP).

  

Para evitar violações da regra de definição única (**ODR - One Definition Rule**) e fugas de memória, a engine adota uma unidade de compilação isolada e uma estrutura RAII (`ImageData`) integrada com o Virtual File System (VFS).

  

## 📌 Isolamento da Unidade de Tradução (`.cpp`)

Bibliotecas _header-only_ que usam diretivas de implementação (`#define STB_IMAGE_IMPLEMENTATION`) não podem ter essas macros definidas em ficheiros de cabeçalho (`.hpp`). Caso contrário, qualquer unidade que as inclua gerará conflitos de símbolos duplicados (_LNK2005 / multiple definition_).

  

A inicialização da implementação fica restrita exclusivamente ao ficheiro:

  

Plaintext

```
engine/src/core/stb_implementation.cpp

```

Nenhum outro ficheiro do projeto deve conter `#define STB_IMAGE_IMPLEMENTATION` ou `#define STB_IMAGE_WRITE_IMPLEMENTATION`.

  

## 🧩 Estrutura RAII: `ImageData`

A desalocação manual com `stbi_image_free` é propensa a erros e esquecimentos. A estrutura `ImageData` encapsula o ponteiro de pixels gerado pela STB, assumindo a gestão do seu ciclo de vida.

  

-   **Namespace:** `hellix::core::ImageData` (Cliente: `hlx::ImageData`)
    
      
    
-   **Propriedades:** `pixels` (`uint8_t*`), `width`, `height` e `channels` (número de componentes, ex: 4 para RGBA).
    
      
    
-   **Semântica de Movimento:** Suporta construtor e operador de atribuição por movimento (`std::move`), proibindo cópias explícitas (`delete`) para proteger a memória de textura contra duplicações acidentais.
    
      
    
-   **Liberação Automática:** Ao sair de escopo, o destrutor invoca `stbi_image_free` no ponteiro de dados.
    
      
    

## 🛠️ Utilitário: `ImageLoader`

A classe utilitária expõe métodos estáticos para leitura via disco (com resolução de caminhos virtuais) e diretamente da memória RAM.

  

### 1. Carregamento via Disco (VFS)

O parâmetro `flipVertically` controla a orientação do eixo vertical $Y$.

  

-   Para **texturas OpenGL**, utiliza-se `flipVertically = true` (padrão).
    
      
    
-   Para **ícones do sistema/GLFW**, utiliza-se `flipVertically = false`.
    
      
    

C++

```
#include <engine/client/core.hpp>

// Carrega textura padrão RGBA invertendo o eixo Y para o OpenGL
hlx::ImageData texture = hlx::ImageLoader::load("assets://textures/wall.png", true, 4);

if (texture.isValid()) {
    // Usar os pixels para criar textura OpenGL
    HLX_INFO("Imagem carregada: {0}x{1}, {2} canais", texture.width, texture.height, texture.channels);
}
// texture é desalocada automaticamente aqui via RAII

```

### 2. Carregamento em Memória (`Buffer`)

Ideal para carregar texturas embutidas em ficheiros binários ou pacotes comprimidos:

  

C++

```
hlx::Buffer rawBuffer = hlx::FileSystem::readBytes("assets://data/package.bin");

// Decodifica imagem a partir do buffer binário contíguo
hlx::ImageData decodedImage = hlx::ImageLoader::loadFromMemory(rawBuffer, true, 4);

```

### 3. Exportação de Imagens (`savePNG`)

Permite capturar o buffer de cor da janela para salvar capturas de ecrã (_screenshots_) ou texturas geradas proceduralmente:

  

C++

```
// Salva um buffer de pixels como imagem PNG através do VFS
bool success = hlx::ImageLoader::savePNG(
    "assets://screenshots/capture.png", 
    width, 
    height, 
    4, 
    pixels
);

```

## 🖥️ Integração com a Janela (`Window::setIcon`)

A janela da HellixEngine utiliza a abstração `ImageLoader` para atribuir o ícone de aplicação. O caminho pode ser definido nas propriedades iniciais da janela (`WindowProps`) ou em tempo de execução via `Window::setIcon()`:

C++

```
// 1. Definição no arranque via WindowProps
hlx::WindowProps props;
props.title = "Meu Jogo";
props.iconPath = "assets://textures/icon.png";

// 2. Ou alteração em tempo de execução
app.getWindow().setIcon("assets://textures/special_event_icon.png");

```