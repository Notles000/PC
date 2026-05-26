# Relatório Detalhado: Arquitetura e Funcionamento do BlindAssist

## 1. Visão Geral

O **BlindAssist** é uma aplicação Android desenvolvida com o objetivo de atuar como um assistente pessoal de inteligência artificial (IA) para pessoas com deficiência visual. A aplicação integra reconhecimento de voz, síntese de voz (TTS), deteção de objetos em tempo real via câmara, OCR (Reconhecimento Ótico de Caracteres) e integração com grandes modelos de linguagem (LLMs) com capacidades de visão computacional (Cloud Vision). 

O assistente é ativado pela palavra de despertar ("Lily") e permite ao utilizador fazer perguntas sobre o ambiente em redor, ler textos, identificar dinheiro e cores, e até ser guiado fisicamente até objetos visíveis.

## 2. Arquitetura do Sistema

O sistema foi desenhado de forma modular, dividindo as responsabilidades de interface, visão, áudio e IA em controladores específicos. A arquitetura tira partido tanto de processamento local (Edge AI) para latência mínima em tarefas críticas, como de processamento na cloud para compreensão semântica avançada.

```mermaid
graph TD
    User((Utilizador)) <--> |Voz / Áudio| SM[SpeechManager / Vosk]
    User <--> |Toque / Háptico| UI[MainActivity]
    
    UI --> VP[VisionPipeline]
    UI --> GC[GemmaController]
    UI --> SM
    
    VP --> |Frames / Objetos| GC
    SM --> |Texto Reconhecido| GC
    GC --> |Resposta de Texto| AG[AudioGuide]
    AG --> |Síntese de Voz| User
    
    subgraph Processamento Local
        VP_MP[MediaPipe ObjectDetector]
        SM_Vosk[VoskWakeWord]
        GC_MLKit[ML Kit OCR]
    end
    
    subgraph Processamento na Cloud
        GC_LLM[OpenRouter API: Gemini/Llama]
    end
    
    VP --> VP_MP
    SM --> SM_Vosk
    GC --> GC_MLKit
    GC --> GC_LLM
```

## 3. Componentes Principais

### 3.1. `MainActivity.kt`
É o ponto de entrada e o gestor da Interface de Utilizador (UI). Embora a aplicação seja desenhada para pessoas com deficiência visual (onde o ecrã não é a principal interface), a `MainActivity` fornece:
- **Gestão de Permissões:** Pede acesso à câmara, microfone e localização.
- **Interações por Toque/Físicas:** Um toque no ecrã para a voz do assistente e inicia a escuta de comandos. O botão de volume para baixo também interrompe a fala.
- **Sensores:** Utiliza o sensor de luminosidade (`Sensor.TYPE_LIGHT`) para ligar automaticamente a lanterna (`torch`) em ambientes escuros, melhorando a precisão da visão computacional.
- **Feedback Háptico:** Fornece vibrações táteis, especialmente úteis para confirmar estados de perigo ou modo SOS.

### 3.2. `SpeechManager.kt` & `VoskWakeWord.kt`
Responsáveis por toda a entrada de áudio.
- **VoskWakeWord:** Um modelo local pequeno (~31MB) descarregado na primeira execução. Funciona offline de forma contínua, poupando bateria, para detetar a palavra-chave ("Lily"). É restrito a um vocabulário muito limitado para evitar falsos positivos.
- **SpeechManager:** Alterna os estados entre a espera pela Wake Word e a escuta ativa do comando do utilizador. Após a palavra de despertar, utiliza o `SpeechRecognizer` nativo do Android para converter o comando longo em texto.

### 3.3. `VisionPipeline.kt`
Processa o feed da câmara em tempo real.
- Utiliza a biblioteca **MediaPipe** da Google com um modelo leve (`efficientdet_lite0.tflite`).
- Extrai "bounding boxes" (caixas delimitadoras), nomes e níveis de confiança dos objetos visíveis na câmara.
- Mantém o `latestBitmap` atualizado para ser enviado para a Cloud quando o utilizador faz perguntas que exigem análise visual complexa.

### 3.4. `GemmaController.kt`
O "cérebro" da aplicação. Processa o texto recebido do utilizador juntamente com o contexto visual. Implementa uma abordagem em **três níveis (Tiers)**:
1. **Tier 0 (Offline ML Kit):** Se o comando for para ler texto (OCR), usa a biblioteca nativa do Google ML Kit. É rápido, fiável e funciona sem internet.
2. **Tier 1 (Cloud Vision):** Se houver internet e o utilizador fizer uma pergunta sobre a cena, cor ou dinheiro, envia o frame da câmara (`bitmap`) em Base64 para modelos multimodais (ex: Gemini 2.5 Flash via OpenRouter).
3. **Tier 2 (Text-Only com Deteção de Objetos):** Se a chamada de visão falhar ou for desnecessária, constrói uma "descrição da cena" baseada na lista de objetos devolvida pelo MediaPipe e envia apenas texto para o modelo LLM.

## 4. Fluxos de Funcionamento

### 4.1. Fluxo de Interação de Voz

```mermaid
sequenceDiagram
    participant User as Utilizador
    participant Vosk as VoskWakeWord
    participant Speech as SpeechManager
    participant Gemma as GemmaController
    participant TTS as AudioGuide

    User->>Vosk: Diz "Lily"
    Vosk->>Speech: Wake Word Detetada
    Speech->>User: Emite som (Earcon)
    Speech->>User: Inicia reconhecimento de fala
    User->>Speech: "O que está na minha frente?"
    Speech->>Gemma: Envia Texto do Comando
    Gemma->>Gemma: Avalia contexto visual + Prompt
    Gemma->>TTS: Devolve resposta ("Vejo uma cadeira à frente.")
    TTS->>User: Lê a resposta em voz alta
    Speech->>Vosk: Volta ao modo de escuta (Wake Word)
```

### 4.2. Fluxo de Navegação Guiada

Se o utilizador disser "Leva-me até à porta", o `GemmaController` entra em modo de navegação.

```mermaid
flowchart TD
    A[Inicia Modo Navegação para 'Porta'] --> B{Porta Detetada pelo MediaPipe?}
    B -- Sim --> C[Calcula área e posição XY]
    C --> D{Área > 30%?}
    D -- Sim --> E[TTS: 'Porta mesmo à sua frente, estenda a mão.']
    D -- Não --> F[TTS: 'Porta ao centro, caminhe na sua direção.']
    B -- Não --> G[TTS: 'Porta não visível, rode devagar.']
    
    E --> H[Aguarda 1 a 3 segundos]
    F --> H
    G --> H
    H --> B
```

## 5. Funcionalidades de Destaque

- **Ativação SOS de Emergência:** Se o utilizador disser palavras como "emergência" ou "chama o 112", o `GemmaController` faz *bypass* a qualquer processamento externo, a aplicação vibra com um padrão de alerta e lança imediatamente o *dialer* (telefone) a ligar para o 112.
- **Gestão Inteligente da Lanterna:** A classe `MainActivity` ouve o sensor de luz ambiente do dispositivo. Se a luminosidade cair abaixo de 3.0 lux, a lanterna liga-se automaticamente e um aviso sonoro informa o utilizador.
- **Gestão de Velocidade de Voz:** Comandos verbais como "fala mais rápido" ou "fala mais devagar" são intercetados localmente para ajustar o `speechRate` do TTS em tempo real, sem necessidade de chamar o LLM externo.
- **Localização Contextual:** Ao consultar a API do LLM, o assistente anexa automaticamente as coordenadas de GPS/morada atual, permitindo que a IA responda corretamente a perguntas como "Onde estou?".

## 6. Conclusão

O **BlindAssist** destaca-se por não ser um mero invólucro (wrapper) de uma API do ChatGPT, mas sim um assistente inteligente e altamente otimizado que combina IA Edge (offline) com IA Cloud. Ao utilizar modelos pequenos localmente para a deteção de obstáculos, OCR e escuta da palavra-passe, o tempo de resposta e o consumo de bateria são mantidos ao mínimo. O recurso à cloud é utilizado apenas quando se necessita de alto nível de cognição para analisar cenas complexas, ler notas de dinheiro ou identificar cores com precisão de linguagem natural.
