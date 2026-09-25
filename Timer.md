# Página 1: Temporizador de Gameplay e Lógica

A classe `Timer` fornece um controle de tempo progressivo simples, com baixo overhead e sem alocações dinâmicas. Foi desenhada para mecânicas de gameplay (como recarga de armas, tempos de espera de habilidades, temporizadores de spawn) e controle de rotinas cíclicas na engine.

  

## 📌 Visão Geral e Namespaces

-   **Namespace Interno (Core):** `hellix::core::Timer`
    
      
    
-   **Namespace do Cliente:** `hlx::Timer`
    
      
    
-   **Cabeçalho Interno:** `engine/include/engine/core/timer.hpp`
    
      
    
-   **Cabeçalho do Cliente:** `engine/client/core.hpp`
    
      
    

## ⚙️ Principais Características

-   **Modos de Execução:** Suporta contagem única (_one-shot_) ou repetição contínua (_loop_).
    
      
    
-   **Compensação de Desvio Temporal (_Drift Compensation_):** Em modo cíclico (`loop = true`), ao atingir o tempo alvo o temporizador subtrai a meta do acumulador (`currentTime -= targetTime`) em vez de simplesmente zerar o valor. Isso preserva os excessos de tempo gerados por flutuações de frame rate (_framerate jitter_), mantendo a precisão temporal consistente a longo prazo.
    
      
    
-   **Sobrecarga para `Timestep`:** Compatibilidade direta com o tipo nativo `hellix::Timestep` da engine ou com valores brutos em ponto flutuante (`float deltaTime`).
    
      
    
-   **Proteção contra Divisão por Zero:** O método `getProgress()` limita o resultado ao intervalo $[0.0, 1.0]$ de forma segura, mesmo se a meta for nula ou negativa.
    
      
    

## 📖 API Pública

### Construtores

C++

```c++
// Construtor padrão (inativo, 0 segundos)
Timer();

// Construtor completo
Timer(float seconds, bool loop = false, bool autoStart = false);

```

### Controles de Estado

**Método:** `start()`

**Retorno:** `void`

**Descrição:** Reinicia a contagem de tempo para `0.0f` e marca o timer como ativo.

**Método:** `stop()`

**Retorno:** `void`

**Descrição:** Para o timer e zera o tempo decorrido.

**Método:** `pause()`

**Retorno:** `void`

**Descrição:** Interrompe o avanço do tempo sem descartar o progresso atual.

**Método:** `resume()`

**Retorno:** `void`

**Descrição:** Retoma a contagem a partir do ponto em que foi pausado.

**Método:** `reset()`

**Retorno:** `void`

**Descrição:** Zera o tempo decorrido preservando o estado de atividade (`active`).

### Atualização e Consulta

**Método:** `update(float dt)`

**Retorno:** `bool`

**Descrição:** Avança o temporizador pelo delta de tempo em segundos. Retorna `true` no frame exato em que a meta é atingida.

**Método:** `update(Timestep ts)`

**Retorno:** `bool`

**Descrição:** Sobrecarga direta que extrai segundos do `ts`.

**Método:** `getProgress()`

**Retorno:** `float`

**Descrição:** Retorna o percentual decorrido normalizado entre `0.0f` e `1.0f`.

**Método:** `getTimeLeft()`

**Retorno:** `float`

**Descrição:** Retorna o tempo restante em segundos até atingir a meta.

**Método:** `isActive()`

**Retorno:** `bool`

**Descrição:** Retorna `true` se o temporizador estiver em contagem ativa.

**Método:** `isLoop()`

**Retorno:** `bool`

**Descrição:** Retorna `true` se o temporizador reinicia automaticamente ao atingir o alvo.

**Método:** `isFinished()`

**Retorno:** `bool`

**Descrição:** Retorna `true` se atingiu o fim e está parado (apenas em modo _one-shot_).

## 💻 Exemplo Prático de Aplicação

C++

```c++
#include <engine/client/core.hpp>

class PlayerLayer : public hellix::core::Layer {
private:
    // Timer com loop disparado automaticamente a cada 2 segundos
    hlx::Timer m_regenerationTimer{2.0f, true, true};

    // Cooldown de 0.4s iniciado manualmente a cada ataque
    hlx::Timer m_attackCooldown{0.4f, false, false};

public:
    void onUpdate(hellix::Timestep ts) override {
        // 1. Processa rotina cíclica
        if (m_regenerationTimer.update(ts)) {
            HLX_INFO("Regenerando vida do jogador...");
        }

        // 2. Processa recarga de ação
        m_attackCooldown.update(ts);

        auto& input = hlx::Input::getInstance();
        if (input.isKeyPressed(hlx::KeyCode::H_KEY_SPACE)) {
            if (!m_attackCooldown.isActive()) {
                HLX_INFO("Ataque desferido!");
                m_attackCooldown.start();
            } else {
                HLX_WARN("Ataque em recarga! Progresso: {0:.1f}%", m_attackCooldown.getProgress() * 100.0f);
            }
        }
    }
};
