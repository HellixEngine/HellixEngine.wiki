# Subsistema de Ficheiros: `FileSystem` (VFS)

O `FileSystem` é o subsistema estático do núcleo da **HellixEngine** responsável pelo carregamento e persistência de dados. Implementa um **Virtual File System (VFS)** que desacopla os ficheiros da aplicação de caminhos absolutos do sistema operativo, gerindo memória contígua via RAII através da estrutura `Buffer`.

  

## Formas de Acesso e Invocação

O subsistema opera através de métodos estáticos e pode ser acedido por dois namespaces:

  

-   **Engine / Core:** `hellix::core::FileSystem` e `hellix::core::Buffer`
    
      
    
-   **Cliente:** `hlx::FileSystem` e `hlx::Buffer`
    
      
    

## Conceito: Pontos de Montagem Virtuais (VFS)

Em vez de recorrer a caminhos relativos ao executável (como `../../assets`), que se quebram com variações do diretório de trabalho (_working directory_), o VFS mapeia esquemas padronizados para pastas físicas do disco:

  

**Esquema Virtual**

**Mapeamento Padrão**

**Finalidade**

`engine://`

`<CurrentPath>/engine/assets/`

Shaders de sistema, fontes embutidas e ícones internos do motor

`assets://`

`<CurrentPath>/assets/`

Modelos, texturas, mapas, áudios e configurações do jogo

### Personalização de Montagens

É possível registar ou remover pontos de montagem em tempo de execução:

  

C++

```
// Registo de um novo alias
hlx::FileSystem::mount("mods://", "D:/Jogos/HellixApp/mods");

// Remoção de um alias
hlx::FileSystem::unmount("mods://");

```

## Resolução de Caminhos Físicos

Para bibliotecas de terceiros que abrem ficheiros diretamente do disco (como o streaming do MiniAudio), utilize a função `resolve()` para obter o caminho canónico do sistema operativo:

  

C++

```
std::filesystem::path fullPath = hlx::FileSystem::resolve("assets://audio/theme.mp3");

// Utilização direta com bibliotecas C (const char*)
const char* physicalPathCStr = fullPath.string().c_str();

```

## Leitura e Escrita de Texto

Ideal para ficheiros de configuração (JSON, YAML), scripts e shaders.

  

-   **`readText(virtualPath)`**: Carrega o ficheiro completo para uma `std::string`. Retorna string vazia caso o ficheiro não exista ou falhe na leitura.
    
      
    
-   **`writeText(virtualPath, content)`**: Grava a string no disco, criando automaticamente as pastas intermediárias necessárias.
    
      
    

C++

```
// Gravação de JSON
std::string jsonConfig = "{\"volume\": 100, \"vsync\": true}";
hlx::FileSystem::writeText("assets://config/settings.json", jsonConfig);

// Leitura de Shader ou JSON
std::string rawJson = hlx::FileSystem::readText("assets://config/settings.json");

```

## Gestão de Binários: Estrutura `Buffer`

Para transferir dados brutos para descodificadores em memória (como `stb_image` e `miniaudio`), a engine disponibiliza a estrutura RAII `Buffer`.

  

### Características do `Buffer`

-   Alocação em bloco contíguo de bytes (`std::byte*`).
    
      
    
-   **Semântica de Movimento (Move Semantics):** Transferência de posse sem custos de cópia.
    
      
    
-   Proibição explícita de cópia (`delete`), evitando duplicações acidentais de texturas pesadas.
    
      
    
-   Conversão rápida de ponteiros via template `.as<T>()`.
    
      
    

### Leitura e Escrita Binária

C++

```
// 1. Criar e gravar um buffer binário
hlx::Buffer writeBuffer(4);
writeBuffer.data[0] = std::byte{0xDE};
writeBuffer.data[1] = std::byte{0xAD};
writeBuffer.data[2] = std::byte{0xBE};
writeBuffer.data[3] = std::byte{0xEF};

hlx::FileSystem::writeBytes("assets://data/header.bin", writeBuffer);

// 2. Ler dados em memória
hlx::Buffer readBuffer = hlx::FileSystem::readBytes("assets://textures/player.png");

if (readBuffer.isValid()) {
    // Integração com STB Image
    int width, height, channels;
    unsigned char* pixels = stbi_load_from_memory(
        readBuffer.as<const unsigned char>(),
        static_cast<int>(readBuffer.size),
        &width, &height, &channels, 4
    );
}

```

## Metadados e Consultas de Ficheiros

**Método**

**Descrição**

`exists(virtualPath)`

Retorna `true` se o ficheiro ou diretório existir no caminho resolvido.

`isDirectory(virtualPath)`

Verifica se o caminho corresponde a um diretório físico.

`getFileSize(virtualPath)`

Retorna o tamanho do ficheiro em bytes (`uint64_t`).

`getLastModifiedTime(virtualPath)`

Retorna o timestamp da última modificação (`std::filesystem::file_time_type`), essencial para sistemas de _hot-reloading_.

## Ciclo de Vida do Subsistema

O subsistema é inicializado e finalizado no ciclo da `Application` e não precisa ser sobrescrito :

  

C++

```
// No construtor da Application (após o sistema de logs):
FileSystem::init();

// No destrutor da Application:
FileSystem::shutdown();

```

> **Nota:** Caso alguma função do `FileSystem` seja invocada antes da chamada explícita de `FileSystem::init()`, o subsistema realiza uma auto-inicialização defensiva para evitar acessos nulos aos pontos de montagem padrão.