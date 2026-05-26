# Projecto Cego — Assistente de Acessibilidade Baseado em IA para Pessoas com Deficiência Visual

**Relatório Académico**
**Data:** Abril de 2026
**Disciplina:** Projeto de Informática / Tecnologias Emergentes
**Plataforma:** Android (Kotlin)

---

## Resumo

O **Projecto Cego** é uma aplicação Android desenvolvida em Kotlin que combina deteção de objetos em tempo real, reconhecimento de voz, síntese de fala e inteligência artificial multimodal para auxiliar pessoas com deficiência visual a perceber e navegar o ambiente ao seu redor. A aplicação integra o modelo EfficientDet-Lite0 via MediaPipe para deteção local de objetos, e o modelo Gemini 2.5 Flash (via OpenRouter) para interpretação visual e conversação em linguagem natural. O sistema funciona inteiramente em português europeu e oferece um modo de navegação guiada por voz que orienta o utilizador em direção a um objeto-alvo.

---

## 1. Introdução

A deficiência visual afeta centenas de milhões de pessoas no mundo. Tecnologias de apoio tradicionais, como bengalas e cães-guia, têm limitações em ambientes complexos ou em situações que exigem reconhecimento de objetos específicos. Sistemas de reconhecimento de imagem baseados em IA representam uma nova geração de ferramentas de acessibilidade, capazes de descrever cenas, identificar objetos e fornecer orientação direcional em tempo real.

O **Projecto Cego** surge como uma resposta prática a este desafio: uma aplicação móvel totalmente autónoma, que transforma o telemóvel num assistente inteligente de perceção do ambiente, acessível através de comandos de voz simples.

### 1.1 Objetivos

- Fornecer descrições de cena em linguagem natural a partir da câmara do dispositivo.
- Permitir interação por voz em português, sem necessidade de conhecimentos técnicos.
- Oferecer navegação guiada em direção a objetos nomeados pelo utilizador.
- Funcionar com múltiplos níveis de qualidade de IA, adaptando-se à disponibilidade de rede.
- Ser inclusivo e acessível, com interface mínima projetada para toque intuitivo.

---

## 2. Arquitetura do Sistema

A aplicação é estruturada em cinco componentes principais, cada um responsável por uma camada funcional distinta:

```
┌──────────────────────────────────────────────────┐
│                   MainActivity                   │
│   (Coordenação UI, Touch, Ciclo de vida)         │
├────────────────┬─────────────────────────────────┤
│ VisionPipeline │        GemmaController          │
│  CameraX +     │  OpenRouter API (Gemini 2.5)    │
│  MediaPipe     │  Fallback models (Llama, Gemma) │
│  EfficientDet  │  Histórico de conversa          │
├────────────────┼─────────────────────────────────┤
│  SpeechManager │         AudioGuide              │
│  Android STT   │    Android TextToSpeech         │
│  pt-PT         │    pt-PT / pt-BR                │
└────────────────┴─────────────────────────────────┘
                    DetectedObject
              (Modelo de dados espaciais)
```

### 2.1 VisionPipeline

Responsável pela captura de vídeo e deteção de objetos. Utiliza a API **CameraX** para gerir o ciclo de vida da câmara e o framework **MediaPipe Tasks Vision** para executar o modelo de deteção **EfficientDet-Lite0** em modo `LIVE_STREAM`.

**Parâmetros de configuração:**
| Parâmetro | Valor |
|---|---|
| Resolução alvo | 640 × 480 px |
| Threshold de confiança | 0,30 (30 %) |
| Máximo de deteções | 8 por frame |
| Intervalo mínimo entre chamadas | 800 ms |
| Formato de imagem de saída | `RGBA_8888` |
| Estratégia de backpressure | `STRATEGY_KEEP_ONLY_LATEST` |

O modelo EfficientDet-Lite0 é um modelo TFLite otimizado para dispositivos móveis, capaz de detetar 90 classes de objetos do COCO dataset com baixa latência. A pipeline mantém sempre os últimos objetos detetados (`latestObjects`) e o último frame (`latestBitmap`) disponíveis para consumo assíncrono pelos outros componentes.

### 2.2 GemmaController

É o núcleo de inteligência artificial da aplicação. Gere chamadas à API de IA e o estado de navegação. Implementa uma estratégia de **três camadas de qualidade**:

**Tier 1 — Visão real (Cloud Vision):**
Envia o frame atual da câmara codificado em Base64 (JPEG, 75 % de qualidade, redimensionado para máx. 640 px de largura) como parte de uma mensagem multimodal ao modelo `google/gemini-2.5-flash` via OpenRouter. Este nível fornece a resposta de maior qualidade.

**Tier 2 — Texto com deteção local:**
Quando a visão falha ou não há frame disponível, usa apenas a lista de objetos detetados pelo EfficientDet (descrição textual da cena) e chama o mesmo modelo via API de texto simples.

**Tier 3 — Modelos gratuitos de fallback:**
Se o modelo primário falhar, tenta sequencialmente:
- `google/gemma-3-27b-it:free`
- `google/gemma-3n-e4b-it:free`
- `meta-llama/llama-3.2-11b-vision-instruct:free`

**Histórico de conversa:** Os últimos 6 turnos de conversa são mantidos em memória e incluídos nas chamadas à API, permitindo continuidade contextual.

**Prompt de sistema:** O assistente é apresentado como "Projecto Cego" — um assistente pessoal para deficientes visuais. Responde sempre em português, inclui data/hora atuais, e adapta o seu comportamento ao modo de navegação ativo.

**Modo de navegação:** Ativado por palavras-chave como "guia-me até", "encontra", "navega até". A cada 3 segundos, o sistema verifica se o objeto-alvo está visível e emite orientações direcionais ("à sua esquerda", "em frente", "muito perto").

### 2.3 DetectedObject

Modelo de dados que representa um objeto detetado, com coordenadas normalizadas (0–1) relativas ao frame. Fornece dois métodos semânticos:

- `horizontalPosition()`: Classifica a posição horizontal em "à sua esquerda" (centerX < 0,38), "em frente" (0,38–0,62) ou "à sua direita" (centerX > 0,62).
- `distance()`: Estima a distância pelo tamanho relativo da bounding box: "muito perto" (área > 25 %), "perto" (> 10 %), "à frente" (> 3 %), "ao longe".

### 2.4 SpeechManager

Gere o reconhecimento de voz usando o `SpeechRecognizer` nativo do Android, configurado para português europeu (`pt-PT`). Implementa um ciclo de vida robusto: após cada sessão (resultado ou erro), o `SpeechRecognizer` é recriado para evitar falhas em dispositivos que não permitem reutilização. O utilizador ativa o microfone pressionando qualquer parte do ecrã e para pressionando novamente.

### 2.5 AudioGuide

Encapsula o `TextToSpeech` do Android, com preferência pela voz portuguesa europeia (`pt-PT`) e fallback para português brasileiro (`pt-BR`). A taxa de fala é ligeiramente acelerada (1,05 ×) para maior eficiência na transmissão de informação.

---

## 3. Interface de Utilizador

A interface é deliberadamente minimalista para maximizar a usabilidade por toque e compatibilidade com leitores de ecrã:

- **SplashActivity:** Ecrã de abertura animado com o logótipo do projeto.
- **MainActivity:** Ecrã único com câmara em fundo completo, texto de status centralizado, banner de navegação e animação ripple durante a escuta.
- **Interação:** Pressionar qualquer zona do ecrã inicia a gravação; soltar envia o comando.
- **Feedback visual:** Animação de três anéis concêntricos pulsantes durante o modo de escuta (1 400 ms por ciclo, desfasados 420 ms entre si).
- **Dot de status:** Verde = sistema ativo; Vermelho = erro ou permissões em falta.

O ecrã permanece sempre ligado (`FLAG_KEEP_SCREEN_ON`) durante o uso.

---

## 4. Stack Tecnológico

| Tecnologia | Versão | Função |
|---|---|---|
| Android SDK | 29–35 (Android 10+) | Plataforma base |
| Kotlin | JVM 17 | Linguagem principal |
| Kotlin Coroutines | 1.8.0 | Assincronismo |
| CameraX | 1.3.4 | Gestão da câmara |
| MediaPipe Tasks Vision | 0.10.14 | Deteção de objetos |
| EfficientDet-Lite0 | TFLite | Modelo de visão local |
| OkHttp | 4.12.0 | Cliente HTTP |
| OpenRouter API | — | Gateway de IA multimodelo |
| Gemini 2.5 Flash | google/gemini-2.5-flash | Modelo principal (visão + texto) |
| Android TTS | nativo | Síntese de fala |
| Android SpeechRecognizer | nativo | Reconhecimento de voz |

---

## 5. Fluxo de Funcionamento

```
[Utilizador prime o ecrã]
        │
        ▼
[SpeechManager: inicia gravação]
[Animação ripple ativa]
        │
[Utilizador solta]
        │
        ▼
[SpeechManager: processa áudio → texto]
        │
        ▼
[GemmaController: processUserCommand()]
   ├─ Verifica palavras de navegação/parar
   ├─ Obtém latestObjects (VisionPipeline)
   ├─ Obtém latestBitmap (frame atual)
   │
   ├─ [Online + bitmap] → Tier 1: Gemini Vision
   ├─ [Online, sem bitmap] → Tier 2: Gemini texto
   └─ [Falha] → Tier 3: Modelos gratuitos
        │
        ▼
[Resposta textual]
   ├─ AudioGuide.speak() → fala em voz alta
   └─ UI: statusText atualizado
        │
[Se modo navegação ativo]
        │
        ▼
[navRunnable: a cada 3 s]
   ├─ Verifica objeto-alvo em latestObjects
   └─ Emite orientação direcional
```

---

## 6. Desafios e Soluções

### 6.1 Compatibilidade do SpeechRecognizer
Muitos dispositivos Android não permitem reutilizar o mesmo `SpeechRecognizer` após um erro. A solução implementada recria o objeto após cada sessão (sucesso ou falha), garantindo funcionamento consistente em diferentes OEMs.

### 6.2 Latência da API de Visão
O envio de imagens via API introduz latência variável. Para mitigar: (1) o frame é redimensionado e comprimido antes do envio; (2) existe uma flag `busy` que impede chamadas simultâneas; (3) o sistema continua funcional em modo texto enquanto aguarda.

### 6.3 Precisão da Deteção Local
O EfficientDet-Lite0 é rápido mas tem precisão limitada. A posição horizontal é determinada por divisão do frame em três zonas (< 38 %, 38–62 %, > 62 %) para evitar instabilidade em objetos na fronteira.

### 6.4 Disponibilidade de Voz Portuguesa
A voz `pt-PT` não está disponível em todos os dispositivos. O `AudioGuide` implementa fallback automático para `pt-BR`, mantendo a compreensibilidade para utilizadores lusófonos.

---

## 7. Limitações e Trabalho Futuro

**Limitações atuais:**
- Requer ligação à internet para o melhor nível de resposta.
- A chave de API está incorporada no código (não recomendado para produção).
- Sem suporte para obstáculos dinâmicos na navegação.
- O modelo EfficientDet-Lite0 tem 90 classes — objetos fora dessas classes não são detetados localmente.

**Melhorias futuras:**
- Processamento completamente offline com modelos LLM no dispositivo (ex: Gemma via ONNX Runtime Android).
- Deteção de obstáculos e estimativa de profundidade monocular.
- Integração com leitores de ecrã nativos (TalkBack).
- Suporte a múltiplos idiomas.
- Modo de escuta contínua (sempre ativo).
- Notificações hápticas para avisos de proximidade.

---

## 8. Conclusão

O Projecto Cego demonstra a viabilidade de integrar múltiplas tecnologias de IA — deteção de objetos local, visão multimodal em nuvem e processamento de linguagem natural — numa única aplicação Android coesa, orientada para acessibilidade. A arquitetura em camadas garante resiliência e degração graciosa, mantendo o sistema útil mesmo em condições de rede adversas. A interface por toque simples e a resposta por voz em português tornam a solução acessível a utilizadores sem formação técnica.

O projeto evidencia como tecnologias emergentes podem ser combinadas para criar impacto social real, reduzindo barreiras de autonomia para pessoas com deficiência visual.

---

## Referências

- Google MediaPipe Tasks — Vision: https://developers.google.com/mediapipe/solutions/vision/object_detector
- EfficientDet: Scalable and Efficient Object Detection (Tan et al., 2020)
- CameraX Android Jetpack: https://developer.android.com/training/camerax
- OpenRouter API: https://openrouter.ai/docs
- Gemini 2.5 Flash — Google DeepMind
- Android TextToSpeech API: https://developer.android.com/reference/android/speech/tts/TextToSpeech
- Android SpeechRecognizer API: https://developer.android.com/reference/android/speech/SpeechRecognizer
- COCO Dataset — Common Objects in Context: https://cocodataset.org
