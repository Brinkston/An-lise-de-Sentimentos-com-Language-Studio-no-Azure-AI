📘 README – Explorando IA e Linguagem Natural no Azure

Este projeto é um pequeno estudo sobre as capacidades de Processamento de Linguagem Natural (PLN) dentro do Azure AI Language, junto com testes do Azure Bot Service e outras ferramentas que ajudam a criar experiências inteligentes de conversação.

A ideia é entender o básico de cada recurso e registrar o que aprendi até agora no bootcamp.

🧠 Processamento de Linguagem Natural no Azure

O Azure oferece vários recursos prontos para analisar textos e trabalhar com linguagem natural. Alguns dos que explorei foram:

📌 Análise de Texto

Extrai informações de textos automaticamente.

É útil para entender documentos, mensagens e dados textuais em geral.

📌 Idioma Predominante

Detecta em qual idioma o texto foi escrito.

Muito útil quando você recebe conteúdo de várias fontes diferentes.

📌 Análise de Sentimento

Classifica o texto como positivo, neutro ou negativo.

Dá para usar em avaliações de clientes, comentários, feedbacks, etc.

📌 Frases-Chave

Extrai as ideias mais importantes de um texto.

Ajuda bastante para resumir conteúdos longos.

📌 Entidades

Identifica elementos concretos no texto, como nomes de lugares, pessoas, organizações, datas e mais.

Serve para estruturar informações que estão “soltas” no texto.

📚 Base de Conhecimento (FAQ) – Perguntas e Respostas

Também aprendi a criar uma Base de Conhecimento usando o recurso de perguntas e respostas do Azure. Basicamente:

Você fornece pares de Pergunta → Resposta.

Também é possível importar um documento já existente, como uma FAQ.

O serviço transforma isso numa espécie de banco que entende linguagem natural.

Depois, é possível conversar com essa base usando um bate-papo integrado no portal.

É como se você estivesse ensinando o modelo a responder perguntas específicas do seu negócio.

🤖 Azure Bot Service

O Azure Bot Service é uma plataforma baseada em nuvem para construir, hospedar e gerenciar bots inteligentes. Aprendi o seguinte:

Ele permite criar bots que conversam de maneira natural.

É integrado com o Azure AI Language para entender melhor as intenções do usuário.

Pode se conectar a vários canais como:

WhatsApp

Telegram

Websites

Microsoft Teams

Facebook Messenger

Entre outros

O legal é que toda infraestrutura já fica pronta na nuvem, então você não precisa configurar servidores.

💬 Compreensão de Linguagem Natural: Intenções, Enunciados e Entidades

Para um bot entender o que o usuário quer dizer, usamos alguns conceitos básicos:

• Enunciado (Utterance)

É o que o usuário realmente diz.
Ex.: “Quero saber o preço”, “Quanto custa?”, “Me diga o valor”.

• Intenção (Intent)

É o objetivo do usuário, aquilo que ele quer fazer.
Ex.: “ConsultarPreço”.

• Entidade (Entity)

São informações específicas dentro do que foi dito.
Ex.: “ar-condicionado”, “plano premium”, “modelo X”.

Isso ajuda o bot a agir corretamente baseado no que o usuário pediu.

🗣️ Reconhecimento e Síntese de Fala

O Azure também tem serviços de:

🎤 Reconhecimento de Fala

Transforma fala em texto.
Usei para testar comandos de voz simples.

🔊 Síntese de Fala

Transforma texto em voz.
Serve para criar assistentes que falam com o usuário.

No Speech Studio, consegui ver exemplos e fazer alguns testes rápidos com vozes diferentes. É bem intuitivo e ótimo para quem está começando.

🧰 Azure Language Studio – Funcionalidades

O Language Studio é o portal onde dá para testar todos esses recursos sem precisar programar nada. Nele, dá para:

Detectar idioma

Analisar sentimento

Extrair frases-chave

Testar entidades

Criar projetos de classificação

Criar base de conhecimento (QnA)

Testar modelos de conversação

É uma ferramenta ótima para entender como IA de linguagem funciona na prática antes de integrar no código.

✔️ O que eu achei até agora

Mesmo sabendo só o básico, deu para aprender bastante coisa. O Azure facilita muito porque você consegue testar tudo visualmente antes de integrar com algum projeto real. Ver como as intenções, entidades, sentimentos e reconhecimento de fala funcionam na prática ajuda muito a entender o potencial da IA.