# 🧠 DIO - Azure Language & Speech Studio Lab

Repositório desenvolvido para o desafio **“Análise de Sentimentos com Language Studio no Azure AI”**, parte do **Bootcamp Avanade - Back-end com .NET e IA**, disponível na plataforma **[DIO (Digital Innovation One)](https://www.dio.me/)**.  
O projeto tem como foco aplicar, de forma prática, os conceitos aprendidos sobre **IA de linguagem e fala** no **Microsoft Azure**, utilizando as ferramentas **Speech Studio** e **Language Studio**.

---

## 🎯 Objetivo do Desafio

O desafio propõe o uso prático dos serviços de **Inteligência Artificial do Azure** para:

- Compreender e aplicar conceitos de **Processamento de Linguagem Natural (NLP)**;  
- Experimentar a **Análise de Sentimentos e Mineração de Opiniões** no **Language Studio**;  
- Explorar a **Transcrição de Áudio em Texto (Speech-to-Text)** no **Speech Studio**;  
- Documentar os resultados e aprendizados em um repositório organizado no **GitHub**.

---

## 🧩 Ferramentas Utilizadas

- **Microsoft Azure AI Services**
  - 🔹 *Language Studio*
  - 🔹 *Speech Studio*
- **Git & GitHub** – controle de versão e documentação
- **Markdown (.md)** – para formatação do README

---

## 🚀 Passo a Passo Realizado

### 🔹 Speech Studio – Transcrição de Fala para Texto

- Ferramenta utilizada: **Azure Speech Studio → Conversational Transcription**
- Áudio testado: [`TalkForAFewSeconds16.wav`](https://github.com/Azure-Samples/cognitive-services-speech-sdk/blob/master/sampledata/audiofiles/TalkForAFewSeconds16.wav)
- Idioma selecionado: **Inglês (US)**  
- Resultado gerado automaticamente:

> “I'll talk for a few seconds so you can recognize my voice in the future.”

O Speech Studio transcreveu o áudio com **alta precisão (confiança média de 0.85)**, conforme indicado no arquivo JSON exportado (`speech_studio_test.json`).  
Esse arquivo contém múltiplas hipóteses de transcrição listadas conforme o grau de confiança — variando entre **0.85 e 0.59** — incluindo pequenas diferenças ortográficas, como *recognize*, *recognise* e *recognized*.  
Cada hipótese apresenta a estrutura temporal de cada palavra (offset e duração), demonstrando como o serviço processa a fala de forma contínua e probabilística.  
Essas informações são valiosas para aplicações que exigem **análise detalhada de desempenho**, **sincronização de legendas** ou **avaliação da precisão do reconhecimento de voz**.

**Captura de Tela – Speech Studio:**  
![Speech Studio Result](./01_speech_studio_transcription.png)

---

### 🔹 Language Studio – Análise de Sentimentos

No **Language Studio**, foi realizada uma análise de sentimentos utilizando o texto:

> “The Garden Table was fantastic—fresh food, friendly staff, and a cozy vibe.  
> My salmon was perfect, and the service was quick.  
> I’ll definitely return!”

- **Idioma:** Inglês (US)  
- **Sentimento do documento:** 🟢 **Positivo**  
- **Confiança geral:** 91%  
  - 91% **Positivo**  
  - 8% **Neutro**  
  - 1% **Negativo**

O modelo interpretou o texto como **fortemente positivo**, devido à presença de expressões com polaridade emocional clara, como *fantastic*, *friendly staff*, *perfect*, *quick service* e *definitely return*.  
Esses termos reforçam o alto índice de confiança positiva e demonstram a capacidade do modelo de identificar tanto o tom geral quanto os aspectos específicos relacionados à satisfação do cliente.

**Captura de Tela – Language Studio:**  
![Language Studio Result](./02_language_studio_sentiment.png)

---

### 🔹 Exportação e Documentação dos Resultados

- Os resultados foram exportados em **JSON**, permitindo visualização das pontuações de confiança e metadados do texto analisado.  
- Esse formato é ideal para integrar com aplicações que monitoram **feedback de clientes**, **avaliações automáticas de texto** ou **análises de reputação** em tempo real.  

---

## 📊 Resultados Obtidos

O **Speech Studio** transcreveu com precisão o áudio `TalkForAFewSeconds16.wav`, retornando:  
> “I'll talk for a few seconds so you can recognize my voice in the future.”

A transcrição foi exata e com alta confiança, demonstrando a eficiência do modelo de **Speech-to-Text** mesmo sem ajustes personalizados.

No **Language Studio**, o texto analisado foi interpretado como **Positivo (91%)**, com 8% neutro e 1% negativo.  
Os aspectos *staff*, *vibe*, *salmon* e *service* foram avaliados com **99–100% de confiança positiva**, refletindo a clareza das expressões de satisfação.

---

## 💡 Conclusões e Aprendizados

- O **Language Studio** é uma ferramenta poderosa para experimentos de NLP sem necessidade de código.  
- O **Speech Studio** permite transcrever áudios com alta precisão e exportar resultados em JSON, possibilitando análises detalhadas sobre confiança e desempenho do modelo.  
- A integração das duas ferramentas demonstra, de forma prática, como **voz e texto podem ser processados conjuntamente** para gerar insights e automações baseadas em IA.  
- O desafio proporcionou uma compreensão clara da aplicação de **Inteligência Artificial do Azure** em contextos reais de linguagem e fala.

---

## 🧠 Recursos Oficiais e Materiais de Apoio

- [Documentação oficial do Language Studio](https://learn.microsoft.com/en-us/azure/ai-services/language-service/)
- [Documentação oficial do Speech Studio](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/)
- [GitHub – Azure Speech SDK Sample Data](https://github.com/Azure-Samples/cognitive-services-speech-sdk/tree/master/sampledata/audiofiles)
- [GitHub Docs – Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

## 👨‍💻 Autor

**Nome:** [Leonardo Moreira](https://github.com/leohpmoreira)  
**LinkedIn:** [linkedin.com/in/leonardohpmoreira](https://www.linkedin.com/in/leonardohpmoreira/)
