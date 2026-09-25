# Página 2: Abstração de Sistema e SO

A classe estática `Platform` unifica o acesso a recursos do sistema operacional hospedeiro, substituindo macros legadas e comandos diretos como `system()` por rotinas nativas de baixo nível compatíveis com **Windows (Win32 NT)** e **Linux (POSIX / X11 / Wayland)**.

  

## 📌 Visão Geral e Namespaces

-   **Namespace Interno (Core):** `hellix::core::Platform`
    
      
    
-   **Namespace do Cliente:** `hlx::Platform`
    
      
    
-   **Cabeçalho Interno:** `engine/include/engine/core/platform.hpp`
    
      
    
-   **Cabeçalho do Cliente:** `engine/client/core.hpp`
    
      
    

## ⚙️ Principais Módulos

### 1. Codificação e Console

No Windows, evita a sobrecarga e abertura indesejada de processos secundários do `system("chcp 65001")`, utilizando chamadas diretas da Win32 API (`SetConsoleOutputCP` e `SetConsoleCP`).

  

-   `Platform::enableUTF8()`: Configura a saída do terminal para renderizar caracteres no padrão UTF-8.
    
      
    
-   `Platform::setLocale(Locale loc)`: Configura a localidade da aplicação (`Locale::PtBR`, `Locale::EnUS` ou `Locale::Default`).
    
      
    
-   `Platform::hideConsole()`, `Platform::showConsole()`, `Platform::toggleConsole()`: Alterna a visibilidade da janela do prompt de comando associada (Windows).
    
      
    
-   `Platform::isConsoleVisible()`: Informa o estado de exibição do console.
    
      
    

### 2. Área de Transferência (Clipboard)

Permite enviar e ler textos puros da área de transferência do sistema operacional sem dependências externas pesadas:

  

-   **No Windows:** Utiliza a Win32 Clipboard API (`OpenClipboard`, `GlobalAlloc`, `CF_TEXT`).
    
      
    
-   **No Linux:** Tenta automaticamente ferramentas nativas de ambiente de desktop (`wl-copy`/`wl-paste` para Wayland ou `xclip` para X11).
    
      
    

C++

```c++
// Copiar para o clipboard
hlx::Platform::setClipboardText("Conteúdo copiado");

// Obter do clipboard
std::string texto = hlx::Platform::getClipboardText();

```

### 3. Caixas de Diálogo Nativas (Message Boxes com UTF-8)

Exibe alertas bloqueantes de interface gráfica do sistema operacional:

  

-   **No Windows:** As strings de entrada (`std::string_view` UTF-8) são convertidas em tempo de execução para **UTF-16 (`std::wstring`)** e despachadas para `MessageBoxW`. Isso garante que caracteres com acentos, cedilhas e símbolos sejam exibidos corretamente no título e no corpo.
    
      
    
-   **No Linux:** Invoca utilitários gráficos do desktop (`zenity` ou `kdialog`), utilizando o console como fallback caso não haja interface gráfica ativa.
    
      
    

Tipos suportados pelo enum `hlx::MessageBoxType`:

  

-   `MessageBoxType::Info`
    
      
    
-   `MessageBoxType::Warning`
    
      
    
-   `MessageBoxType::Error`
    
      
    

C++

```c++
hlx::Platform::showMessageBox(
    "Atenção!", 
    "Configuração de vídeo atualizada com sucesso.", 
    hlx::MessageBoxType::Info
);

```

### 4. Integração com o Navegador e Pastas

Abre links da web no navegador padrão ou abre pastas no explorador de arquivos local (`ShellExecuteW/A` no Windows e `xdg-open` no Linux):

  

C++

```c++
// Abre a documentação online
hlx::Platform::openURL("https://github.com/usuario/hellix-engine");

// Abre o diretório de dados salvos
hlx::Platform::openURL("C:/Users/usuario/Saved Games");
```
