# Meu Portfólio / My Portfolio

🇧🇷 [Português](#-português) | 🇺🇸 [English](#-english)

---

<a id="-português"></a>
## 🇧🇷 Sobre Mim

Meu nome é Eliezer, sou um brasileiro de 42 anos que perdeu a visão aos oito anos de idade devido a um erro médico e glaucoma congênito. Em 2005, superei uma grave fraude financeira que, em vez de me desmotivar, fortaleceu minha resiliência; desde então, minha experiência profissional abrange áreas como negociação forex e intermediação de negócios.

Sou formado em Gestão em TI com ênfase em Internet das Coisas pela UNIVESP (Universidade Virtual do Estado de São Paulo) e, em julho de 2027, estarei me formando em Engenharia da Computação na mesma universidade, com foco em programação Python, Rust, JavaScript, TypeScript e Go, Inteligência Artificial (IA), React e acessibilidade em camada zero. Busco um estágio de pelo menos 200 horas (remunerado ou não) ou um emprego fixo como Assistente de Desenvolvedor ou Desenvolvedor Júnior, ambos em regime home office, mas analiso propostas em outras áreas. Minha meta é conquistar independência financeira para dar uma vida mais digna à minha família; fora da tecnologia, sustento minha fé em Cristo e contribuo com minha igreja tocando clarinete.

📺 **Reportagem sobre minha trajetória (TV Univesp - *Vídeo em Português*):** [Clique aqui para assistir](https://www.youtube.com/watch?v=5wwI92UQvrQ)

## 🇧🇷 Projetos que estou desenvolvendo atualmente:

### 1. Audivise: Assistente de Enquadramento para Videoconferências
**Descrição:** Sistema assistivo de enquadramento facial para pessoas com deficiência visual. Durante videoconferências e gravações, ele acompanha a posição do rosto do usuário pela câmera e fornece feedback falado em tempo real — "mova o celular para a direita", "abaixe um pouco a câmera", "aproxime o rosto da câmera" — até anunciar "Enquadramento perfeito!". Todo o processamento é 100% local e offline (sem servidor ou nuvem), garantindo privacidade total. O motor de decisão é escrito em Rust compilado para WebAssembly, funciona em 27 idiomas (incluindo línguas RTL como árabe e hebraico) e a lógica de enquadramento foi verificada matematicamente usando métodos formais. Criado no Projeto Integrador V da graduação em Engenharia de Computação da Univesp e evoluído para uma versão autoral, focada em dar total autonomia ao usuário em seu próprio dispositivo.
**Tecnologias Utilizadas:** Rust, WebAssembly (WASM), MediaPipe Face Landmarker, Web Speech API, HTML5, CSS3, JavaScript, Lean 4 (Verificação Formal).
**Repositório:** https://github.com/eliezer-tavares/audivise

### 2. Clarifica.ai: Extensão de Navegador de Acessibilidade com IA Local
**Descrição:** Extensão de navegador que leva acessibilidade universal a qualquer página web com Inteligência Artificial processada 100% localmente, garantindo privacidade total — nenhum texto, imagem ou dado de navegação sai do computador do usuário. Oferece perguntas e respostas sobre o conteúdo da página, resumos em português, descrição de imagens, legendas CC ao vivo, transcrição de áudio, OCR, tradução de inglês para português, leitura em voz alta, Modo Leitura Essencial, filtros para daltonismo, perfis neurodivergentes sincronizados (TEA, TDAH, Dislexia) e painel de auditoria WCAG em tempo real. Arquitetada como entrega da disciplina Projeto Integrador VI da graduação em Engenharia de Computação da Univesp.
**Tecnologias Utilizadas:** JavaScript, Chrome Manifest V3, Web Workers, Edge AI (DistilBART, ViT-GPT2, DistilBERT-SQuAD, Whisper, TrOCR, Opus-MT), Web Speech API, aria-live.
**Repositório:** https://github.com/eliezer-tavares/clarifica-ai

### 3. safe-json-extract: Extração Segura de JSON Gerado por LLMs
**Descrição:** Biblioteca JavaScript de nível de produção e zero dependências para extrair, validar, reparar e normalizar JSON gerado por modelos de linguagem (LLMs), resolvendo o problema comum de respostas que misturam JSON com texto natural, vêm embrulhadas em markdown ou chegam truncadas. Oferece 12 funções puras exportadas, tratamento de erros estruturado que nunca lança exceções e compatibilidade com Node.js (versão 18 ou superior), Bun, Deno e navegadores, funcionando com saídas de provedores como OpenAI, Anthropic Claude, Google Gemini, xAI Grok, Alibaba Qwen, DeepSeek e Ollama.
**Tecnologias Utilizadas:** JavaScript (biblioteca zero dependências), Node.js (≥ 18), Bun, Deno, Navegadores.
**Repositório:** https://github.com/eliezer-tavares/safe-json-extract

### 4. Vitrine que Fala: E-commerce Acessível com IA
**Descrição:** Plataforma de e-commerce open-source criada com acessibilidade como prioridade, em que a IA gera descrições de imagens (alt-text) para 100% do catálogo de produtos em seis idiomas — português (Brasil), inglês (EUA), indonésio, tailandês, vietnamita e chinês tradicional — e toda a experiência de compra funciona perfeitamente apenas com leitor de tela e teclado. Inclui o modo "No-Eyes Experience", que simula como usuários cegos interagem com o site, conformidade com as diretrizes WCAG 2.2 AA, navegação por teclado com foco visível e busca semântica multilíngue. Arquitetura de microsserviços em Go (API Gateway, Catálogo, Pedidos e Worker de Alt-Text), frontend em React com TypeScript e serviço de visão computacional em Python.
**Tecnologias Utilizadas:** Go (microsserviços), TypeScript, React, Python (Florence-2-base, Opus-MT, Tesseract, multilingual-e5-small), PostgreSQL com pgvector, Redis Streams, Docker.
**Repositório:** https://github.com/eliezer-tavares/vitrine-que-fala

## 🇧🇷 Publicações Científicas

Além dos projetos, mantenho preprints publicados no Zenodo sobre engenharia de software, filosofia computacional e uma nova lógica que comecei a desenvolver antes mesmo de ingressar na UNIVESP. Pelo menos dois desses trabalhos estão completamente traduzidos para mais de 20 idiomas.

- **ORCID:** https://orcid.org/0009-0007-2577-8635
- **Publicações no Zenodo:** https://zenodo.org/communities/transcendental-symbiotic-logic

## 🇧🇷 Habilidades

- **Linguagens de Programação:** JavaScript, TypeScript, Rust, Go, Python, HTML5, CSS3
- **Inteligência Artificial e Machine Learning:** Edge AI (modelos rodando localmente no navegador), Whisper, DistilBART, ViT-GPT2, DistilBERT-SQuAD, TrOCR, Opus-MT, Florence-2-base, MediaPipe Face Landmarker, Tesseract (OCR), multilingual-e5-small (embeddings)
- **Web e Navegador:** React, WebAssembly (WASM), Web Workers, Chrome Manifest V3, Web Speech API, aria-live
- **Backend, Dados e Infraestrutura:** Node.js (≥ 18), Bun, Deno, PostgreSQL com pgvector, Redis Streams, Docker
- **Acessibilidade:** WCAG 2.2 AA, leitores de tela, navegação por teclado, alt-text gerado por IA
- **Métodos Formais:** Lean 4 (Verificação Formal)

## 🇧🇷 Contato

- **Telegram:** eliezertavaresdeoliveira
- **LinkedIn:** https://www.linkedin.com/in/eliezer-tavares-de-oliveira-625a6b40/
- **Facebook:** https://www.facebook.com/eliezer.tavares.oliveira/
- **Instagram:** https://www.instagram.com/eliezertavaresdeoliveira
- **E-mail:** contact@eliezertavaresdeoliveira.com

---

<a id="-english"></a>
## 🇺🇸 About Me

My name is Eliezer, I am a 42-year-old Brazilian who lost his sight at the age of eight due to medical malpractice and congenital glaucoma. In 2005, I overcame a serious financial scam that, instead of demotivating me, strengthened my resilience; since then, my professional experience has covered areas such as forex trading and business brokerage.

I hold a degree in IT Management with an emphasis on Internet of Things from UNIVESP (Virtual University of the State of São Paulo), and in July 2027 I will graduate in Computer Engineering from the same university, with a focus on Python, Rust, JavaScript, TypeScript, and Go programming, Artificial Intelligence (AI), React, and zero-layer accessibility. I am looking for an internship of at least 200 hours (paid or unpaid) or a full-time position as a Developer Assistant or Junior Developer, both in a remote/home office setup, but I am also open to proposals in other areas. My goal is to achieve financial independence to provide a more dignified life for my family; outside of technology, I sustain my faith in Christ and contribute to my church by playing the clarinet.

📺 **Feature story about my journey (TV Univesp - *Video in Portuguese*):** [Click here to watch](https://www.youtube.com/watch?v=5wwI92UQvrQ)

## 🇺🇸 Projects I am currently developing:

### 1. Audivise: Assistive Framing Assistant for Videoconferences
**Description:** An assistive facial framing system for visually impaired people. During video calls and recordings, it tracks the user's face position through the camera and provides real-time spoken feedback — "move the phone to the right", "lower the camera a bit", "bring your face closer to the camera" — until it announces "Perfect framing!". All processing is 100% local and offline (no server or cloud), ensuring total privacy. The decision engine is written in Rust compiled to WebAssembly, works in 27 languages (including RTL languages such as Arabic and Hebrew), and the framing logic was mathematically verified using formal methods. It was created for the Integrative Project V course of the Computer Engineering degree at Univesp and evolved into a personal version, focused on giving users full autonomy on their own devices.
**Technologies Used:** Rust, WebAssembly (WASM), MediaPipe Face Landmarker, Web Speech API, HTML5, CSS3, JavaScript, Lean 4 (Formal Verification).
**Repository:** https://github.com/eliezer-tavares/audivise

### 2. Clarifica.ai: Local AI Accessibility Browser Extension
**Description:** A browser extension that brings universal accessibility to any web page with Artificial Intelligence processed 100% locally, ensuring total privacy — no text, images, or browsing data ever leaves the user's computer. It offers questions and answers about the page content, summaries in Portuguese, image descriptions, live CC captions, audio transcription, OCR, English-to-Portuguese translation, read aloud, Essential Reading Mode, color blindness filters, synchronized neurodivergent profiles (ASD, ADHD, Dyslexia), and a real-time WCAG audit panel. It was architected as a deliverable for the Integrative Project VI course of the Computer Engineering degree at Univesp.
**Technologies Used:** JavaScript, Chrome Manifest V3, Web Workers, Edge AI (DistilBART, ViT-GPT2, DistilBERT-SQuAD, Whisper, TrOCR, Opus-MT), Web Speech API, aria-live.
**Repository:** https://github.com/eliezer-tavares/clarifica-ai

### 3. safe-json-extract: Safe JSON Extraction from LLM Output
**Description:** A production-grade, zero-dependency JavaScript library to extract, validate, repair, and normalize JSON generated by Large Language Models (LLMs), solving the common problem of responses that mix JSON with natural language, come wrapped in markdown, or arrive truncated. It offers 12 exported pure functions, structured error handling that never throws exceptions, and compatibility with Node.js (version 18 or higher), Bun, Deno, and browsers, working with outputs from providers such as OpenAI, Anthropic Claude, Google Gemini, xAI Grok, Alibaba Qwen, DeepSeek, and Ollama.
**Technologies Used:** JavaScript (zero-dependency library), Node.js (≥ 18), Bun, Deno, Browsers.
**Repository:** https://github.com/eliezer-tavares/safe-json-extract

### 4. Vitrine que Fala (Speaking Storefront): Accessible AI-Powered E-commerce
**Description:** An open-source e-commerce platform built with accessibility as a priority, where AI generates image descriptions (alt-text) for 100% of the product catalog in six languages — Portuguese (Brazil), English (US), Indonesian, Thai, Vietnamese, and Traditional Chinese — and the entire shopping experience works flawlessly with a screen reader and keyboard only. It includes the "No-Eyes Experience" mode, which simulates how blind users interact with the site, WCAG 2.2 AA compliance, keyboard-only navigation with visible focus, and multilingual semantic search. It runs on a Go microservices architecture (API Gateway, Catalog, Orders, and Alt-Text Worker), a React frontend in TypeScript, and a Python computer vision service.
**Technologies Used:** Go (microservices), TypeScript, React, Python (Florence-2-base, Opus-MT, Tesseract, multilingual-e5-small), PostgreSQL with pgvector, Redis Streams, Docker.
**Repository:** https://github.com/eliezer-tavares/vitrine-que-fala

## 🇺🇸 Scientific Publications

In addition to the projects, I maintain preprints published on Zenodo covering software engineering, computational philosophy, and a new logic I began developing even before joining UNIVESP. At least two of these works are fully translated into more than 20 languages.

- **ORCID:** https://orcid.org/0009-0007-2577-8635
- **Zenodo Publications:** https://zenodo.org/communities/transcendental-symbiotic-logic

## 🇺🇸 Skills

- **Programming Languages:** JavaScript, TypeScript, Rust, Go, Python, HTML5, CSS3
- **Artificial Intelligence and Machine Learning:** Edge AI (models running locally in the browser), Whisper, DistilBART, ViT-GPT2, DistilBERT-SQuAD, TrOCR, Opus-MT, Florence-2-base, MediaPipe Face Landmarker, Tesseract (OCR), multilingual-e5-small (embeddings)
- **Web and Browser:** React, WebAssembly (WASM), Web Workers, Chrome Manifest V3, Web Speech API, aria-live
- **Backend, Data and Infrastructure:** Node.js (≥ 18), Bun, Deno, PostgreSQL with pgvector, Redis Streams, Docker
- **Accessibility:** WCAG 2.2 AA, screen readers, keyboard-only navigation, AI-generated alt-text
- **Formal Methods:** Lean 4 (Formal Verification)

## 🇺🇸 Contact

- **Telegram:** eliezertavaresdeoliveira
- **LinkedIn:** https://www.linkedin.com/in/eliezer-tavares-de-oliveira-625a6b40/
- **Facebook:** https://www.facebook.com/eliezer.tavares.oliveira/
- **Instagram:** https://www.instagram.com/eliezertavaresdeoliveira
- **Email:** contact@eliezertavaresdeoliveira.com
