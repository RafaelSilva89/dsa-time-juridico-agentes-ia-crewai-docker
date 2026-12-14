# Time Jurídico de Agentes de IA com CrewAI — do teste local à API em Docker

⚖️ **Projeto 2** do curso **Construção e Deploy de Agentes de IA**, da Data Science Academy: um **time de agentes de IA** que pesquisa um tema jurídico, organiza as informações e entrega um relatório pronto. Em ordem:

- **O time** — três agentes montados com **CrewAI** e o LLM `gpt-4o` da **OpenAI**: um **Pesquisador**, um **Assistente Jurídico** e um **Criador de Relatórios**
- **O serviço** — o time vira uma **API** com **FastAPI**, servida pelo **Uvicorn** dentro de um container **Docker**, isolado do sistema operacional
- **O consumo** — uma **aplicação cliente** envia o tema para a API e recebe o relatório de volta

> ### ⭐ O resultado
> Com o container no ar, basta executar `python dsa_cliente_api.py`: o cliente envia o tema *"Jurisprudência de prisão em segunda instância no Brasil"* e o relatório aparece no terminal, com introdução, histórico das decisões do STF, implicações e conclusão. → [Etapa 4 — Consumindo a API](#etapa-4--consumindo-a-api)

Este README explica **o que cada arquivo faz e o que ele acrescenta ao anterior**, para um leigo acompanhar o aprofundamento do projeto.

---

## Visão geral

![Arquitetura do time jurídico de agentes de IA, com teste local e deploy em Docker](arquitetura-linkedin.svg)

**Como ler o desenho, em linguagem simples** (os números seguem os círculos do diagrama):

1. **Teste local (azul).** Você executa `Agentes/dsa_time_agentes.py`. O script aciona o time diretamente e o relatório volta para o terminal. Não há API nem Docker nesse caminho.
2. **Via Docker (verde).** Você executa `dsa_cliente_api.py`, que envia o tema para `http://localhost:8000/execute`.
3. Dentro do container, o **Uvicorn** recebe o pedido, o **`app.py`** (FastAPI) confere os dados e chama o time de agentes.
4. Os três agentes trabalham **em sequência**: pesquisa → organização → relatório.
5. Os três "pensam" com o `gpt-4o`. Só o Pesquisador tem ferramentas de busca: **DuckDuckGo** e **Wikipedia**.
6. A API devolve o relatório em JSON, e o cliente mostra o texto no terminal.

> A imagem também está em [`arquitetura-linkedin.png`](arquitetura-linkedin.png), em alta resolução.

---

## O time de agentes

Um **agente de IA** é um programa que usa um LLM para decidir o que fazer e pode chamar **ferramentas** para buscar dados. Um **time** reúne agentes com papéis diferentes. *Analogia:* um escritório em que uma pessoa pesquisa, outra organiza o material e a terceira redige o documento final.

| Ordem | Agente | O que faz no projeto | Ferramentas | Temperatura |
|---|---|---|---|---|
| 1º | **Pesquisador**<br>(`Analista de Pesquisa Sênior`) | Pesquisa o tema, reúne informações e resume as principais descobertas | DuckDuckGo e Wikipedia | `0.7` |
| 2º | **Assistente Jurídico** | Com o perfil de especialista em Direito brasileiro, limpa, trata e organiza o que foi pesquisado | Nenhuma | `0.2` |
| 3º | **Criador de Relatórios** | Transforma o material organizado em um relatório claro e estruturado | Nenhuma | `0.5` |

- A **temperatura** controla a variação das respostas. O Assistente Jurídico usa a mais baixa, porque precisa ser mais consistente.
- Todos têm `allow_delegation=True`: um agente pode **pedir ajuda ou fazer perguntas** a um colega. O CrewAI oferece isso como duas ferramentas internas, *Delegate work to coworker* e *Ask question to coworker*.

### As ferramentas do Pesquisador

| Ferramenta | Para que serve |
|---|---|
| **DuckDuckGo Search** | Busca geral na web |
| **Wikipedia Search** | Consulta artigos da Wikipedia, úteis para contexto e histórico |

O próprio agente **decide qual usar e quando**, com base na descrição de cada ferramenta.

### As peças do CrewAI

| Peça | O que é |
|---|---|
| `role` | O cargo do agente no time |
| `goal` | O objetivo que orienta suas decisões |
| `backstory` | A história do agente: experiência, especialidade e estilo |
| `Task` | Uma tarefa: o que fazer, quem faz e qual resultado se espera |
| `Crew` | O time: junta os agentes e as tarefas |
| `kickoff()` | O "pode começar": executa as tarefas e devolve o relatório |

`role`, `goal` e `backstory` entram no prompt enviado ao LLM, que passa a responder com aquele perfil. Como as tarefas são sequenciais, **o resultado de uma serve de contexto para a próxima**.

---

## A evolução do código, em quatro etapas

O time de agentes é **o mesmo** do começo ao fim. O que evolui é **a forma de usá-lo**: de um script no terminal até um serviço que outras aplicações podem consumir.

| Etapa | Arquivo | O que acrescenta | Tema pesquisado |
|---|---|---|---|
| **1. Teste local** | [`Agentes/dsa_time_agentes.py`](Agentes/dsa_time_agentes.py) | O time de agentes funcionando | Fixo no script |
| **2. API** | [`Deploy/app.py`](Deploy/app.py) | Uma porta de entrada para o time, via HTTP | Recebido na requisição |
| **3. Docker + Uvicorn** | [`Deploy/Dockerfile`](Deploy/Dockerfile) | Ambiente isolado, com a API sempre à espera de pedidos | Recebido na requisição |
| **4. Cliente** | [`Deploy/dsa_cliente_api.py`](Deploy/dsa_cliente_api.py) | Uma aplicação que consome a API | Enviado pelo cliente |

---

### Etapa 1 — Teste local no terminal

📄 [`Agentes/dsa_time_agentes.py`](Agentes/dsa_time_agentes.py)

**O que faz.** Cria os três agentes, entrega a eles o tema e imprime o relatório no terminal.

**Como o código faz.**
- Carrega a `OPENAI_API_KEY` do arquivo `.env` e interrompe a execução se ela não existir.
- Cria as ferramentas de busca, um LLM para cada agente e os três agentes.
- A função `dsa_execute_time_agentes(topic)` monta as tarefas, cria o `Crew` e chama `kickoff()`.
- `verbose=True` mostra o passo a passo: qual agente está trabalhando, qual ferramenta usou e o que respondeu.

**Por que assim.** É o protótipo: confirma que o time funciona antes de investir no deploy. A limitação é que só quem tem o código e o ambiente Python instalados consegue usá-lo.

📸 **O teste local completo**, de cima para baixo: o Pesquisador consulta o DuckDuckGo e a Wikipedia, o Assistente Jurídico organiza o material, o Criador de Relatórios escreve o texto e o resultado final é impresso em branco.

![Saída do teste local no terminal, com o trabalho de cada agente e o relatório final](imagens/saida_terminal_1.png)

---

### Etapa 2 — O time vira uma API com FastAPI

📄 [`Deploy/app.py`](Deploy/app.py) — **este script é a API**

**O que acrescenta.** Uma porta de entrada: em vez de abrir o código para mudar o tema, qualquer programa pode enviá-lo por HTTP e receber o relatório.

#### FastAPI em linguagem simples

Uma **API** é um ponto de contato entre programas. Pense em um restaurante: você não entra na cozinha para pedir o prato, você fala com o **garçom**. Ele anota o pedido, confere se está completo, leva à cozinha e traz o prato pronto.

Neste projeto, a cozinha é o time de agentes e o garçom é o `app.py`, criado com **FastAPI**, uma biblioteca Python para construir APIs.

![Como o FastAPI recebe, confere, aciona os agentes e devolve a resposta, com o código do app.py traduzido](imagens/fastapi-explicado.svg)

**Como ler o desenho:**

1. **O que ele faz com cada pedido.** Recebe o tema, confere, aciona os agentes e devolve o relatório.
2. **O código traduzido.** São poucas linhas, e cada uma tem um papel na história do restaurante. A função `dsa_execute_time_agentes` é a mesma da etapa 1, reaproveitada.
3. **Pedido certo × pedido errado.** A conferência é automática: se faltar o campo `topic`, o FastAPI recusa o pedido **antes** de acionar os agentes, sem gastar créditos da OpenAI.

**O que trafega entre o cliente e a API** (formato JSON):

| Direção | Conteúdo |
|---|---|
| Pedido → | `{"topic": "Jurisprudência de prisão em segunda instância no Brasil"}` |
| ← Resposta | `{"result": {"raw": "Relatório sobre a Jurisprudência...", ...}}` |

**Um bônus do FastAPI:** ele cria sozinho uma página de testes. Com a API no ar, abra `http://localhost:8000/docs` e envie um tema pelo navegador, sem escrever código.

**Por que assim.** A lógica dos agentes fica em um arquivo e a comunicação em outro. Cada parte pode mudar sem quebrar a outra.

---

### Etapa 3 — Deploy com Docker e Uvicorn

📄 [`Deploy/Dockerfile`](Deploy/Dockerfile)

**O que acrescenta.** Um ambiente isolado do sistema operacional, com Python, bibliotecas e código no mesmo pacote. O time deixa de depender do que está instalado em cada computador.

**Conceito.** A **imagem** é a receita pronta; o **container** é a receita em execução.

**O que o `Dockerfile` faz:**

| Instrução | O que faz |
|---|---|
| `FROM python:3.12` | Parte de uma imagem que já tem Python |
| `WORKDIR /app` e `COPY . .` | Cria a pasta de trabalho e copia os arquivos do projeto |
| `RUN pip install ...` | Instala as bibliotecas |
| `EXPOSE 8000` | Documenta a porta usada pela API |
| `CMD ["uvicorn", "app:app", ...]` | Inicia o Uvicorn quando o container sobe |

#### Uvicorn em linguagem simples

O FastAPI é o garçom, mas alguém precisa manter a porta aberta e receber quem chega. Esse é o papel do **Uvicorn**: um servidor que fica **sempre ligado, escutando a porta 8000**. Ele recebe cada pedido, entrega ao FastAPI e devolve a resposta ao cliente. Sem ele, o `app.py` seria só um arquivo parado.

![O papel do Uvicorn: o caminho de um pedido, o atendimento em paralelo e o comando que inicia a API](imagens/uvicorn-explicado.svg)

**Como ler o desenho:**

1. **O caminho de um pedido.** O tema vai do cliente até os agentes, e o relatório faz o caminho inverso.
2. **Fila × paralelo.** O Uvicorn recebe os pedidos e o FastAPI executa cada um em uma *thread* (uma linha de execução) separada. Assim, um pedido não precisa esperar o anterior terminar. O ganho está em atender **vários pedidos ao mesmo tempo**: o tempo de um único relatório continua dependendo dos agentes e do LLM.
3. **O comando do `Dockerfile`.** Em `uvicorn app:app`, o primeiro `app` é o arquivo `app.py` e o segundo é a variável criada em `app = FastAPI()`.

#### O que é o Uvicorn, em termos técnicos

O Uvicorn é um servidor **ASGI** (*Asynchronous Server Gateway Interface*) ultrarrápido, baseado no framework `asyncio` e otimizado para desempenho com Python. Ele é utilizado para servir aplicações web assíncronas, como APIs desenvolvidas com FastAPI ou Starlette.

Ele serve para lidar com requisições HTTP de forma eficiente, aproveitando recursos modernos de assincronia para suportar múltiplas conexões simultaneamente, com baixa latência e alto *throughput*. Além disso, permite o uso de WebSockets e outras funcionalidades assíncronas, sendo ideal para aplicações em tempo real.

No contexto do deploy de uma API, o Uvicorn substitui servidores de desenvolvimento, como o nativo do Flask, e pode ser combinado com servidores como o Gunicorn para maior robustez e escalabilidade em produção.

#### Quando a API está pronta

1. `docker build` constrói a **imagem**.
2. `docker run` cria e inicia o **container**, que já sobe com o Uvicorn.
3. Quando o log mostra `Uvicorn running on http://0.0.0.0:8000`, **a API está inicializada e pronta para ser usada**.

📸 **O container criado no Docker Desktop**, com a porta `8000:8000` (no print ele está parado; o botão ▶ o inicia):

![Container dsap1deploy listado no Docker Desktop](imagens/app_docker_1.png)

📸 **A API no ar**, à espera de pedidos:

![Log do container com o Uvicorn em execução na porta 8000](imagens/app_docker_2.png)

---

### Etapa 4 — Consumindo a API

📄 [`Deploy/dsa_cliente_api.py`](Deploy/dsa_cliente_api.py) — **ao executar este script, estamos consumindo a API**

**O que acrescenta.** O outro lado da conversa: uma aplicação que roda **fora do container** e usa o time de agentes sem conhecer CrewAI, LLM ou ferramentas. Ela só precisa do endereço da API.

**Como o código faz.**
1. Envia um `POST` para `http://localhost:8000/execute` com o tema:
   ```json
   {"topic": "Jurisprudência de prisão em segunda instância no Brasil"}
   ```
2. Espera o time terminar. O código `200` indica que a API respondeu.
3. Lê o campo `result.raw`, onde está o texto do relatório, e o imprime no terminal.

**Por que assim.** Este cliente é um script simples, mas o mesmo pedido poderia vir de um site, de um aplicativo ou de um sistema da empresa.

📸 **Dentro do container:** ao receber o pedido, o time entra em ação e o primeiro agente começa a pesquisa:

![Log do container com o Pesquisador iniciando a tarefa](imagens/app_docker_3_consumindo_API.png)

📸 **No terminal do cliente:** o relatório recebido da API:

![Relatório jurídico recebido pela aplicação cliente](imagens/saida_terminal_2_Docker.png)

---

## Como rodar

> **A chave da OpenAI não acompanha o projeto.** Crie um arquivo `.env` em `Agentes/` e outro em `Deploy/`, com o conteúdo abaixo, **sem espaços ao redor do `=`** (o `--env-file` do Docker não os aceita):
> ```
> OPENAI_API_KEY=<SUA_CHAVE>
> ```
> Cada execução usa a API da OpenAI, que é paga.

### 1. Teste local

```bash
cd Agentes
conda create --name agenticaidsap2 python=3.12
conda activate agenticaidsap2
conda install pip
conda install -c conda-forge chroma-hnswlib=0.7.6   # Windows: versão já compilada
pip install -r requirements.txt

python dsa_time_agentes.py
```

### 2. Via Docker

Com o Docker Desktop aberto, a partir da pasta raiz do projeto:

```bash
cd Deploy
docker build -t dsa-multi-agentes-api .
docker run -d --name dsap1deploy -p 8000:8000 --env-file .env dsa-multi-agentes-api
docker logs dsap1deploy          # confira a linha "Uvicorn running on..."

python dsa_cliente_api.py        # consome a API (precisa da biblioteca requests)
```

Para parar e iniciar o container de novo:

```bash
docker stop dsap1deploy          # para o container
docker start dsap1deploy         # inicia de novo, sem reconstruir
```

> 🔒 **Proteção da chave:** o [`.gitignore`](.gitignore) impede que o `.env` vá para o GitHub, e o [`Deploy/.dockerignore`](Deploy/.dockerignore) impede que ele seja copiado para dentro da imagem. O container recebe a chave só na execução, pelo `--env-file`.

---

## Ajustes de compatibilidade

| Ponto | O que acontece | Como foi resolvido |
|---|---|---|
| **Busca no DuckDuckGo** | O LangChain importa o pacote antigo `duckduckgo_search`, substituído pelo `ddgs` | O arquivo local `duckduckgo_search.py` "traduz" as chamadas antigas para o `ddgs` |
| **Wikipedia** | O site limita (erro 429) quem usa a identificação padrão da biblioteca | O script define uma identificação própria com `wikipedia.set_user_agent(...)` |
| **`chroma-hnswlib` no Windows** | A instalação pelo `pip` pode exigir compilação | Instalar a versão `0.7.6`, já compilada, pelo `conda-forge` |
| **Versões novas do CrewAI** | Recomendam a classe `LLM` e ferramentas do próprio CrewAI, no lugar de objetos do LangChain | O projeto fixa `crewai==0.102.0` no `requirements.txt` |

---

## Limitações

- **IA generativa comete erros.** O relatório é um ponto de partida e não substitui a análise de um profissional do Direito. Confira sempre as fontes e as decisões citadas.
- **A busca pode voltar vazia.** No teste local registrado acima, o DuckDuckGo não trouxe resultados e o Pesquisador recorreu à Wikipedia.
- **Erros do time chegam com código `200`.** A função devolve a falha como texto, e o cliente mostra "Resposta inesperada da API". O detalhe aparece no campo `result` da resposta.
- **O uso simultâneo não foi testado.** A API aceita pedidos em paralelo, mas todos usam os mesmos agentes, criados uma única vez quando ela inicia.
- **A API não tem autenticação.** Está adequada para estudo local; em produção, precisaria de controle de acesso.

---

## Arquivos do projeto

| Arquivo | Conteúdo |
|---|---|
| **`Agentes/`** | **Teste local** |
| [`dsa_time_agentes.py`](Agentes/dsa_time_agentes.py) | O time de agentes, com comentários explicando cada parâmetro |
| [`duckduckgo_search.py`](Agentes/duckduckgo_search.py) | Camada de compatibilidade com o `ddgs` |
| [`requirements.txt`](Agentes/requirements.txt) · [`LEIAME.txt`](Agentes/LEIAME.txt) | Bibliotecas e roteiro de execução |
| **`Deploy/`** | **API em Docker** |
| [`dsa_time_agentes.py`](Deploy/dsa_time_agentes.py) | O mesmo time, importado pela API |
| [`app.py`](Deploy/app.py) | A API (FastAPI) |
| [`Dockerfile`](Deploy/Dockerfile) | A receita da imagem Docker |
| [`.dockerignore`](Deploy/.dockerignore) | Mantém o `.env` fora da imagem Docker |
| [`dsa_cliente_api.py`](Deploy/dsa_cliente_api.py) | A aplicação cliente |
| [`duckduckgo_search.py`](Deploy/duckduckgo_search.py) | Camada de compatibilidade com o `ddgs` |
| [`requirements.txt`](Deploy/requirements.txt) · [`LEIAME.txt`](Deploy/LEIAME.txt) | Bibliotecas e roteiro de execução |
| **Raiz** | |
| [`.gitignore`](.gitignore) | Mantém o `.env` e arquivos temporários fora do GitHub |
| [`arquitetura-linkedin.svg`](arquitetura-linkedin.svg) · [`.png`](arquitetura-linkedin.png) | O desenho da arquitetura |
| [`imagens/`](imagens) | Prints do teste local e do deploy em Docker, e os desenhos que explicam o FastAPI e o Uvicorn |

---

## Glossário

| Termo | Em uma linha |
|---|---|
| **Agente de IA** | Programa que usa um LLM para decidir e agir, podendo chamar ferramentas. |
| **API** | Ponto de contato que permite a um programa usar outro. |
| **ASGI** | Padrão de comunicação entre servidores e aplicações web assíncronas em Python. |
| **Cliente** | Programa que envia pedidos a uma API. |
| **Container** | Ambiente isolado em execução, criado a partir de uma imagem Docker. |
| **CrewAI** | Biblioteca Python para montar times de agentes de IA. |
| **Deploy** | Colocar uma aplicação no ar para ser usada. |
| **Endpoint** | Um endereço da API, como `/execute`. |
| **`.env`** | Arquivo com segredos (a chave da OpenAI), fora do código. |
| **FastAPI** | Biblioteca Python para criar APIs. |
| **Imagem Docker** | Pacote com o código e tudo de que ele precisa para rodar. |
| **JSON** | Formato de texto usado para trocar dados entre programas. |
| **Jurisprudência** | Conjunto de decisões dos tribunais sobre um tema. |
| **LLM** | Modelo de linguagem: o "cérebro" dos agentes. |
| **POST** | Tipo de requisição HTTP usado para enviar dados. |
| **Thread** | Linha de execução; várias permitem atender pedidos em paralelo. |
| **Uvicorn** | Servidor que recebe as requisições HTTP e as entrega ao FastAPI. |
