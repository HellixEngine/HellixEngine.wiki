# Bem-vindo à Wiki da HellixEngine

A **HellixEngine** é um motor de jogo modular desenvolvido em C++, concebido com foco em baixo acoplamento, portabilidade e arquitetura limpa de baixo nível.

---

## 🧭 Navegação Rápida

* [[Arquitetura Geral]] — Visão detalhada da divisão de camadas e fluxo do motor.
* [[Guia de Instalação e Compilação]] — Pré-requisitos (CMake, compiladores) e passos de build.
* [[Sistema de Eventos]] — Propagação orientada a eventos e despacho seguro.
* [[Gestão de Input]] — Subsistema de teclado, mouse, eixos virtuais e vínculos de ações.
* [[Padrões de Código e Convenções]] — Regras de estilo C++, formatação e convenções de commit.

---

## 🏗️ Estado Atual do Projeto

O desenvolvimento foca-se na consolidação do **Core** e na infraestrutura de base da aplicação, garantindo uma fundação estável e independente antes da integração dos pipelines gráficos avançados.

### Módulos Concluídos / Funcionais
- **Core Loop & Timestep:** Ciclo de execução com controlo de delta time em milissegundos e segundos.
- **Sistema de Log:** Integração de `spdlog` encapsulada por macros de núcleo (`HELLIX_*`) e de cliente (`HLX_*`).
- **Pilha de Camadas (LayerStack):** Gestão de camadas de lógica (`Layer`) e sobreposições (`Overlay`), com controlo estrito de propagação de eventos.
- **InputManager:** Mapeamento extensível via X-Macros sobre GLFW, com suporte a atalhos compostos, limites de arraste de mouse (*drag & drop*), variações de cursor (*delta*) e eixos 2D.

### Módulos em Desenvolvimento / Planeamento
- **Virtual File System (VFS):** Abstração de montagens virtuais (`engine://`, `assets://`) e carregamento binário/texto.
- **Biblioteca Matemática:** Tipos vetoriais e matriciais nativos da Hellix.
- **Renderer API:** Contexto gráfico, buffers e shaders desacoplados do núcleo.

---

## 📦 Ecossistema e Dependências

As dependências externas encontram-se isoladas na pasta `vendor/`:

| Biblioteca | Finalidade Principal |
| :--- | :--- |
| **GLFW** | Criação de janelas multiplataforma e contexto de input |
| **GLAD** | Carregamento de funções OpenGL |
| **spdlog** | Sistema de registo e diagnóstico assíncrono/rápido |
| **STB** | Descodificação de texturas e imagens via memória |
| **MiniAudio** | Reprodução de áudio e streaming de som |
| **nlohmann/json** | Serialização e análise de ficheiros de configuração |
| **pybind11** | Interligação e suporte a scripts em Python |

---

## 🚀 Filosofia Arquitetural

1. **Núcleo Isolado:** Ferramentas de desenvolvimento e depuração pesadas (como o Dear ImGui) pertencem a camadas externas e ao editor, nunca ao núcleo do motor de execução.
2. **Abstração sobre a API de Janela:** Toda a entrada e gestão de contexto do sistema operativo é intermediada por interfaces limpas para facilitar futuras migrações ou novos alvos de plataforma.
3. **Consistência de Tipagem:** Estruturas seguras com enums tipados (`enum class`) e prevenção de poluição de macros globais.