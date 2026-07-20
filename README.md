# VLMs na Prática: Fundamentos, Modelos e Execução Local

## Objetivo

O objetivo deste estudo foi compreender os fundamentos dos Vision Language Models (VLMs), modelos de inteligência artificial capazes de processar simultaneamente imagens e texto. A pesquisa buscou responder dúvidas práticas relacionadas ao funcionamento desses modelos, suas limitações, diferenças entre soluções populares e possibilidades de execução local em computadores domésticos.

Além do aprendizado conceitual, o estudo teve como foco analisar a aplicação prática dos VLMs para tarefas de descrição de imagens, classificação visual e catalogação automática de conteúdo multimídia.

---

## Fontes Utilizadas

### Vídeo

* https://www.youtube.com/watch?v=trYjGml_ouk

### Artigos e Documentação

* https://huggingface.co/blog/vlms
* https://www.ibm.com/think/topics/vision-language-models
* https://arxiv.org/abs/2405.17247

---

## Perguntas Utilizadas no NotebookLM

### 1. Quais erros iniciantes cometem?

Objetivo: identificar os erros mais comuns ao iniciar estudos sobre VLMs e compreender diferenças em relação à visão computacional tradicional.

### 2. Como começar bem no uso de VLMs?

Objetivo: compreender os conceitos fundamentais necessários para iniciar estudos e experimentação com modelos multimodais.

### 3. Faz mais sentido usar uma ferramenta Local ou Online?

Objetivo: analisar vantagens e desvantagens de soluções executadas localmente em comparação com serviços em nuvem.

### 4. Fale sobre o moondream2, você precisa treinar a IA ou ela já vem pronta para uso?

Objetivo: entender o funcionamento de VLMs compactos e verificar a necessidade de treinamento adicional.

### 5. Quais as principais diferenças entre o moondream2 e o LLaVA?

Objetivo: comparar modelos populares considerando desempenho, tamanho, requisitos de hardware e casos de uso.

### 6. O que acontece se eu jogar um arquivo com resolução de 4K no moondream?

Objetivo: compreender limitações relacionadas à resolução das imagens processadas pelos modelos.

### 7. Vale mais a pena mandar o arquivo em 4K e deixar o moondream resolver ou redimensionar previamente?

Objetivo: investigar boas práticas de preparação de imagens para inferência.

### 8. Quais VLMs são mais indicados para execução local em computadores domésticos?

Objetivo: identificar modelos adequados para hardware doméstico.

### 9. Qual ferramenta possui mais velocidade de execução?

Objetivo: compreender os fatores que influenciam a velocidade de inferência em modelos multimodais.

---

## Engenharia de Prompts e Cicatrizes

Durante o estudo, foi possível perceber que perguntas muito amplas tendiam a gerar respostas genéricas e pouco aplicáveis.

Por exemplo, perguntar apenas "O que é um VLM?" produzia respostas introdutórias úteis, porém superficiais. Já perguntas específicas, como comparações entre Moondream2 e LLaVA ou análises sobre processamento de imagens 4K, produziram respostas mais detalhadas e alinhadas ao objetivo da pesquisa.

Outro aprendizado importante foi perceber que os VLMs possuem limitações práticas relacionadas à resolução das imagens e ao hardware disponível. Inicialmente, a expectativa era que imagens em alta resolução fossem totalmente aproveitadas pelos modelos, mas o estudo mostrou que muitas arquiteturas realizam redimensionamento automático antes da inferência.

Essas descobertas ajudaram a compreender melhor como escolher modelos adequados para cada cenário de uso.

---

# Miniguia de Estudos

## O que são VLMs?

Vision Language Models (VLMs) são modelos de inteligência artificial capazes de compreender informações visuais e textuais simultaneamente.

Enquanto os Large Language Models (LLMs) trabalham apenas com texto, os VLMs conseguem interpretar imagens, responder perguntas sobre conteúdo visual e gerar descrições detalhadas.

---

## Como Funcionam?

Os VLMs combinam dois componentes principais:

### Encoder Visual

Responsável por transformar imagens em representações numéricas.

### Encoder Textual

Responsável por transformar textos em representações vetoriais.

### Espaço de Embeddings Compartilhado

Ambos os tipos de informação são projetados para um mesmo espaço matemático, permitindo que imagens e textos relacionados fiquem próximos entre si.

---

## Principais Aplicações

* Busca visual
* Classificação de imagens
* Legendas automáticas (Image Captioning)
* OCR multimodal
* Assistentes visuais
* Perguntas e respostas sobre imagens (VQA)
* Robótica
* Sistemas de recomendação

---

## Principais Modelos

### CLIP

Modelo da OpenAI focado no alinhamento entre imagens e textos.

### LLaVA

Combina modelos de linguagem com codificadores visuais para criar assistentes multimodais avançados.

### Qwen-VL

Família de modelos multimodais desenvolvida pela Alibaba, com versões compactas e avançadas.

### Moondream2

Modelo compacto com aproximadamente 2 bilhões de parâmetros, focado em eficiência e execução local.

---

## Execução Local

### Vantagens

* Maior privacidade
* Sem custos recorrentes por requisição
* Funcionamento offline
* Menor dependência de terceiros

### Desvantagens

* Exige hardware adequado
* Menor desempenho em comparação com modelos proprietários de grande escala
* Maior responsabilidade de manutenção

---

## Local vs Online

| Critério          | Local                  | Online              |
| ----------------- | ---------------------- | ------------------- |
| Privacidade       | Alta                   | Média               |
| Custo Inicial     | Alto                   | Baixo               |
| Custo Contínuo    | Baixo                  | Variável            |
| Desempenho        | Dependente do hardware | Geralmente superior |
| Facilidade de Uso | Média                  | Alta                |
| Escalabilidade    | Limitada               | Elevada             |

---

## Principais Aprendizados

* Nem todo problema visual exige um VLM.
* Modelos menores podem ser suficientes para muitos casos de uso.
* A qualidade dos prompts influencia significativamente os resultados.
* Imagens de alta resolução frequentemente são redimensionadas antes da inferência.
* Modelos locais oferecem excelente custo-benefício para experimentação e privacidade.

---

# Glossário

### VLM

Vision Language Model.

### LLM

Large Language Model.

### Embedding

Representação vetorial utilizada pelos modelos.

### Zero-Shot Learning

Capacidade de realizar tarefas sem treinamento adicional.

### Fine-Tuning

Processo de especialização de um modelo para uma tarefa específica.

### CLIP

Modelo multimodal criado pela OpenAI.

### VQA

Visual Question Answering.

### OCR

Reconhecimento óptico de caracteres.

### Transformer

Arquitetura base da maioria dos modelos modernos.

### Inferência

Processo de utilização do modelo já treinado.

### Dataset

Conjunto de dados utilizado para treinamento.

### CNN

Rede Neural Convolucional.

---

# Prompts Reutilizáveis

## Revisão Rápida

Explique [CONCEITO] para um iniciante em até 10 tópicos.

## Comparação

Compare [MODELO A] e [MODELO B] considerando desempenho, requisitos de hardware e casos de uso.

## Estudo Técnico

Explique como funciona [TECNOLOGIA] internamente.

## Aplicação Prática

Quais problemas do mundo real podem ser resolvidos utilizando [MODELO]?

## Revisão de Conteúdo

Crie 10 perguntas de múltipla escolha sobre [TEMA].

## Resumo

Produza um resumo executivo sobre [TEMA].

## Glossário

Crie um glossário contendo os principais termos relacionados a [TEMA].

---

## Conclusão

O estudo demonstrou que os Vision Language Models representam uma evolução significativa da inteligência artificial multimodal. A integração entre linguagem e visão amplia consideravelmente as possibilidades de interação entre humanos e máquinas, permitindo aplicações que vão desde a catalogação automática de imagens até assistentes visuais avançados.

Através do NotebookLM foi possível consolidar conhecimento, testar estratégias de prompting e compreender melhor os desafios e oportunidades relacionados ao uso de VLMs em ambientes locais e na nuvem.
