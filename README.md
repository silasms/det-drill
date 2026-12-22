# 🎯 DET Drill Pro — Duolingo English Test Complete Suite (B2/C1)

Suíte completa e multiplataforma (**Linux**, **macOS Apple Silicon M1/M2/M3/M4** e **Windows 10/11**) de treinamento intensivo para o **Duolingo English Test (DET)**, projetada com engenharia pedagógica para atingir e superar a faixa **95–125+ pontos (CEFR B2/C1 — Meta Pós-Graduação/UFRJ)**.

---

## ✨ Principais Recursos

1. **Geração 100% Dinâmica em Lotes via IA (Google Gemini 3.5 Flash-Lite / 3.8 Flash)**:
   * Nada é estático ou decorado. Todos os exercícios são gerados sob medida no nível acadêmico B2/C1 com controle de inéditos (`seen_history.json`) e **Pre-Fetching em segundo plano (`0ms` de latência)**.
2. **Simulador Oficial de Todas as Modalidades do DET + Motor Adaptativo CAT**:
   * **`T) Treino Inteligente do Dia (Smart Coach 15 min)`**: Circuito guiado automático de 3 etapas focado no seu subscore menos treinado/mais fraco + seu DNA de Erros + Esteira Lexical.
   * **`M) Simulado Oficial Adaptativo CAT (B1 ➔ C2)`**: Exame oficial adaptativo onde o nível (`Theta` 75–155) sobe ou desce em tempo real a cada seção, gerando Certificado Oficial das 4 subnotas.
   * **`1) Read & Complete (C-Test / Fill in the Blanks)`**: Lacunas matemáticas oficiais, navegação livre (`>` pular, `<` voltar, `?` pista morfológica) e geração de flashcards **Cloze Nativos** apenas da frase-alvo.
   * **`3) Read & Select`**: Lotes dinâmicos de palavras acadêmicas reais vs. pseudo-palavras convincentes (com bloqueio cognitivo contra envio de palavras falsas ao Anki).
   * **`4) Listen & Type`**: Ditado com **voz humana natural** (Google TTS MP3 em cache), **Diff colorido palavra por palavra**, áudio tocando na **frente** do card no Anki e ciclo de **Fixação Ativa**.
   * **`5) Interactive Writing (5 min + 3 min Follow-up)`**: Etapa 1 (5 min) + Etapa 2 oficial (3 min) + **Cirurgia de Reescrita Ativa** da sua frase mais fraca na hora.
   * **`6) Interactive Reading (4 Etapas Encadeadas)`**: *Complete the Sentences*, *Complete the Passage*, *Identify the Idea* e *Title the Passage* em uma única sessão.
   * **`7) Vocab & Transitions`**: Questões inéditas de conectivos e vocabulário acadêmico C1.
   * **`8) Speaking Simulator (90s)`**: Suporte aos modos **Read, Then Speak**, **Listen, Then Speak** e **Speak About the Photo (90s)** com avaliação multimodal sobre a transcrição real da sua voz e ciclo **Second Shot**.
   * **`9) Write About the Photo (60s)`**: Download automático de **fotografias documentais reais** avaliadas por **Visão Computacional Multimodal** + **Cirurgia de Reescrita Ativa**.
   * **`L) Interactive Listening + Summarize the Conversation (75s)`**: Diálogo acadêmico falado em 3 turnos + resumo cronometrado de 75 segundos.
   * **`W) Writing Coach & Structure Memory Gym`** e **`K) Speaking Coach & Fluency Gym`**.
   * **`U) Atualizador Multi-Máquinas via Git`**.
3. **Profundidade Cognitiva Longitudinal (`cognitive_profile.json`)**:
   * **DNA Longitudinal de Erros**: Rastreia padrões gramaticais, sintáticos, morfológicos e fonéticos recorrentes entre sessões e injeta esse histórico nos prompts da IA.
   * **Esteira Viva de Maestria C1/C2 (45+ termos)**: Evolui cada palavra de *Passiva (Aquisição)* ➔ *Ativada na Escrita* ➔ *Dominada na Fala sob Pressão 🏆*.
4. **Anki 2.0 Cirúrgico (`0ms` + Curadoria & Doutor Anki)**:
   * **Porteiro Inteligente & Triagem Rápida**: Bloqueia stopwords A1/A2 e pseudo-palavras, desduplica conceitos, gera **Cloze Nativos (`{{c1::...}}`)** e micro-correções atômicas (<7s de revisão), além do **Doutor Anki** (`S ➔ 8` ou `det-drill --anki-doctor`) para limpar e reparar decks antigos.

---

## 📂 Estrutura do Projeto

```text
det-drill-pro/
├── det_drill.py            # Motor principal multiplataforma do simulador DET
├── det_photo_viewer.py     # Visualizador gráfico de fotos com cronômetro de 60s (Tkinter/Pillow)
├── install.py              # Instalador universal multiplataforma (Python)
├── install-linux-mac.sh    # Script de instalação rápida para Linux e macOS (M1/M2/M3/M4)
├── install-windows.bat     # Instalador de duplo-clique para Windows 10/11
├── requirements.txt        # Dependências Python (google-genai, Pillow)
├── data/                   # Acervo inicial de questões, catálogo e fotografias
└── README.md               # Este guia de instalação e uso
```

---

## 🚀 Como Instalar em Cada Sistema Operacional

### 🍎 1. macOS (MacBook Air / Pro — Apple Silicon M1 / M2 / M3 / M4 ou Intel)

1. **Instale o FFmpeg** (usado para gravar o microfone no *Speaking* e reproduzir áudio):
   ```bash
   brew install ffmpeg python-tk
   ```
2. **Execute o instalador na pasta do projeto**:
   ```bash
   chmod +x install-linux-mac.sh
   ./install-linux-mac.sh
   ```
3. **Inicie o simulador de qualquer lugar no Terminal**:
   ```bash
   det-drill
   ```
   > 💡 *No macOS, o programa utiliza automaticamente o player nativo `afplay`, o sintetizador humano `say -v Samantha` como fallback offline, a captura de microfone via `AVFoundation` e a pasta oficial do Anki em `~/Library/Application Support/Anki2/User 1/collection.media`.*

---

### 🐧 2. Linux (Fedora / Ubuntu / Debian / Arch)

1. **Instale os pacotes multimídia e Tkinter do sistema**:
   * **Fedora**:
     ```bash
     sudo dnf install -y python3-tkinter python3-pip ffmpeg espeak-ng
     ```
   * **Ubuntu / Debian**:
     ```bash
     sudo apt update && sudo apt install -y python3-tk python3-pip ffmpeg espeak-ng
     ```
2. **Execute o instalador**:
   ```bash
   chmod +x install-linux-mac.sh
   ./install-linux-mac.sh
   ```
3. **Inicie o simulador**:
   ```bash
   det-drill
   ```

---

### 🪟 3. Windows 10 / 11

1. **Pré-requisitos**:
   * Instale o **Python 3.10+** em [python.org](https://www.python.org/downloads/) (marque a caixa **"Add Python to PATH"** na instalação).
   * Instale o **FFmpeg** via Winget no PowerShell:
     ```powershell
     winget install Gyan.FFmpeg
     ```
2. **Instalação**:
   * Dê dois cliques em **`install-windows.bat`** (ou rode `python install.py` no PowerShell/CMD).
3. **Como rodar**:
   * Abra um novo terminal (PowerShell ou CMD) e digite:
     ```powershell
     det-drill
     ```
   * Ou dê dois cliques no atalho gerado **`run-det-drill.bat`** dentro da pasta.

---

## 🔗 Configurando a Chave do Google Gemini e o AnkiConnect

### 1. Chave do Google Gemini AI
* Crie sua chave gratuitamente no [Google AI Studio](https://aistudio.google.com/).
* Você pode colar a chave durante a instalação (`install.py`), definir a variável de ambiente `GEMINI_API_KEY`, ou abrir o `det-drill`, digitar **`S` (Configurações)** e escolher a opção **`3) Google Gemini AI Key`**.

### 2. Integração Automática com o Anki (AnkiConnect)
1. Abra o **Anki** no seu computador.
2. Vá em **Ferramentas (Tools) ➔ Extensões (Add-ons) ➔ Obter Extensões (Get Add-ons)**.
3. Insira o código oficial do **AnkiConnect**:
   ```text
   2055492159
   ```
4. Reinicie o Anki. Mesmo se você treinar com o Anki fechado, o `det-drill` salva todos os cards gerados em um buffer local (`pending_anki_cards.json`) e sincroniza automaticamente assim que o Anki for aberto!
