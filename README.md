# 🚀 Miniguia de APIs com Python & FastAPI (usando IA + NotebookLM)

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como parte de um desafio prático com foco no uso de Inteligência Artificial como ferramenta de **aprendizagem ativa**.

A proposta foi criar um **Caderno Temático utilizando o NotebookLM**, aplicando:

* Curadoria de conteúdo
* Engenharia de prompts
* Organização do conhecimento técnico

O tema escolhido foi:

> 💡 **APIs com Python — do básico ao avançado, com foco em FastAPI**

Esse tema foi escolhido levando em consideração o tema do bootcamp e algumas dificuldades que obtive ao assistir as aulas, achei que seria conveniente ter um guia de estudo utilizando as fontes mais confiáveis (documentação) para voltar a estaca zero e tirar dúvidas sobre os conceitos que ainda não haviam sido totalmente fixados.

---

## 🎯 Objetivos de Estudo

* Entender o funcionamento de APIs na prática
* Aprender conceitos fundamentais como HTTP, REST e JSON
* Consumir APIs com Python (`requests`)
* Construir APIs modernas com FastAPI
* Aplicar boas práticas de desenvolvimento
* Utilizar IA de forma estratégica para acelerar o aprendizado

---

## 📚 Curadoria de Fontes

As seguintes fontes foram utilizadas no NotebookLM para embasar o estudo:

* 📄 [Documentação oficial do FastAPI](https://fastapi.tiangolo.com/)
* 📄 [Documentação da Requests](https://requests.readthedocs.io/en/latest/)
* 📄 [Guia REST (conceitos)](https://restfulapi.net/)
* 📄 [Documentação da OpenAI (API)](https://developers.openai.com/api/docs)
* 📄 [Tutorial prático (FastAPI + projeto real)](https://realpython.com/fastapi-python-web-apis/)

> 🔎 Todas as fontes foram selecionadas com foco em qualidade técnica e aplicabilidade prática.

---

## 🧠 Engenharia de Prompts

Durante o estudo, a IA foi utilizada de forma iterativa, refinando perguntas para obter respostas mais precisas.

### 🔹 Prompts Iniciais

```text
Explique o que são APIs de forma simples, depois evolua para uma explicação técnica incluindo REST, HTTP e JSON.
```

```text
Explique APIs com exemplos práticos em Python usando requests.
```

```text
Compare REST com outras abordagens de API.
```

```text
Explique passo a passo como criar uma API com FastAPI.
```

```text
Quais são as melhores práticas ao desenvolver APIs com FastAPI?
```

---

### 🔹 Refinamento de Prompts

Exemplo de evolução:

📉 Prompt genérico:

```text
Explique APIs
```
Resposta obtida: No ecossistema Python, o trabalho com APIs envolve tanto a criação de serviços (utilizando frameworks como FastAPI) quanto o consumo de dados de outros sistemas (utilizando a biblioteca Requests). Uma API funciona como um contrato ou interface que permite a comunicação entre o cliente (interface do usuário) e o servidor (armazenamento de dados), garantindo que ambos possam evoluir de forma independente
.
Abaixo, detalho como essas duas frentes funcionam na prática:
1. Construindo APIs com FastAPI
O FastAPI é um framework moderno e de alta performance projetado para construir APIs baseadas em padrões abertos como OpenAPI e JSON Schema
.
Configuração Inicial: Para começar, instala-se o framework junto com um servidor ASGI (como o Uvicorn) através do comando pip install "fastapi[standard]"
.
Estrutura Básica: Você cria uma instância da aplicação e utiliza decoradores Python para definir as rotas e os métodos HTTP (GET, POST, PUT, DELETE)
.
Validação com Pydantic: O FastAPI utiliza modelos Pydantic para definir a estrutura dos dados de entrada (corpo da requisição). Isso garante que os dados recebidos correspondam exatamente ao que a API espera antes mesmo da função ser executada
.
Parâmetros: É possível capturar dados via Path Parameters (partes variáveis da URL para identificar recursos específicos) ou Query Parameters (usados para filtrar ou especificar uma busca, como /items?status=active)
.
2. Consumindo APIs com a biblioteca Requests
Para interagir com APIs existentes (como a do OpenAI ou de serviços de clima), a biblioteca Requests é a ferramenta padrão por ser intuitiva e "feita para seres humanos"
.
Requisições Simples: Com apenas uma linha, é possível realizar uma operação de leitura (GET) ou de criação (POST) de dados
.
Manipulação de JSON: A biblioteca lida automaticamente com a decodificação de respostas em formato JSON, transformando-as em dicionários Python para fácil manipulação
.
3. Conceitos Arquiteturais Chave (REST)
A maioria das APIs em Python segue o estilo REST (Representational State Transfer), que se baseia em princípios fundamentais:
Stateless (Sem Estado): Cada requisição deve conter todas as informações necessárias para que o servidor a entenda, sem depender de contextos anteriores
.
Interface Uniforme: Utiliza URIs (Uniform Resource Identifiers) para identificar recursos e métodos HTTP padronizados para agir sobre eles
.
Representação de Recursos: Os dados são trocados em formatos como JSON, que representam o estado atual de um recurso no servidor
.
Benefícios de usar Python para APIs
Documentação Automática: O FastAPI gera interfaces interativas como o Swagger UI (/docs) e o ReDoc (/redoc) automaticamente a partir do seu código, facilitando o teste e a integração por outros desenvolvedores
.
Performance com Async: O uso de funções assíncronas (async def) permite que a API lide com múltiplas requisições simultaneamente, sendo ideal para tarefas que envolvem espera, como consultas a bancos de dados ou chamadas a outras APIs
.
Segurança: Suporte nativo para configurações de CORS (permitindo que navegadores em outros domínios acessem sua API com segurança) e autenticação via OAuth2 com tokens JWT
.
Gostaria que eu criasse um guia prático com flashcards sobre os principais métodos HTTP e códigos de status para ajudar na sua memorização?

📈 Prompt refinado:

```text
Explique APIs como se eu fosse iniciante, usando analogias e depois conecte com conceitos técnicos como HTTP e JSON.
```
Resposta obtida: ste guia progressivo explica o conceito de APIs, partindo de uma visão simples até os detalhes técnicos de arquitetura e transferência de dados.
1. O que é uma API? (Explicação Simples)
De forma simplificada, uma API (Interface de Programação de Aplicações) funciona como um contrato ou uma interface que permite que dois sistemas de software diferentes se comuniquem e troquem informações entre si
.
O objetivo principal é a separação de preocupações: o sistema que solicita a informação (chamado de cliente) não precisa saber como o sistema que fornece a informação (o servidor) funciona internamente; ele apenas precisa saber como fazer o pedido corretamente
.
2. O Protocolo de Comunicação: HTTP
Para que essa "conversa" aconteça na web, as APIs utilizam geralmente o protocolo HTTP. Ele define operações padronizadas para manipular os dados, conhecidas como métodos ou verbos
:
GET: Usado para recuperar ou ler informações de um recurso
.
POST: Utilizado para enviar novos dados e criar um recurso
.
PUT: Serve para atualizar dados existentes
.
DELETE: Usado para remover informações
.
3. O Estilo Arquitetural: REST
REST (Representational State Transfer) não é um protocolo ou padrão, mas sim um estilo de arquitetura amplamente utilizado para construir APIs modernas
. Para que uma API seja considerada RESTful, ela deve seguir alguns princípios orientadores
:
Recursos e URIs: No REST, tudo (um usuário, uma imagem, um documento) é um recurso identificado de forma única por um URI (Identificador de Recurso Uniforme)
.
Stateless (Sem Estado): Cada requisição feita pelo cliente ao servidor deve conter todas as informações necessárias para que o servidor entenda e processe o pedido. O servidor não armazena contexto de conversas anteriores
.
Interface Uniforme: Define uma forma consistente de interação entre clientes e servidores, facilitando a escalabilidade e a visibilidade do sistema
.
Sistema em Camadas: O cliente não sabe se está conectado diretamente ao servidor final ou a um intermediário (como um balanceador de carga), o que melhora a segurança e o desempenho
.
4. O Formato de Troca de Dados: JSON
Quando o cliente e o servidor trocam informações em uma API REST, eles usam representações desses recursos
. O formato mais comum e padrão para essas representações é o JSON (JSON Schema)
.
O JSON é popular porque é leve, fácil de ser lido por humanos e facilmente convertido para tipos de dados em linguagens de programação
. Frameworks modernos como o FastAPI automatizam esse processo, convertendo dados complexos de Python para JSON (e vice-versa) de forma transparente para o desenvolvedor
.
5. Ferramentas e Prática
Construção: Para criar APIs de alto desempenho em Python, utiliza-se o FastAPI, que oferece documentação interativa automática (como o Swagger UI) para testar as rotas diretamente no navegador
.
Consumo: Para "falar" com uma API existente e realizar requisições HTTP de forma simples, a biblioteca Requests é a ferramenta padrão em Python
.
Gostaria que eu gerasse um quiz para testar seu conhecimento sobre os princípios das APIs REST e métodos HTTP?

---

### ⚠️ Cicatrizes (Aprendizados)

Durante o processo, alguns desafios foram identificados:

* Respostas genéricas → resolvido com prompts mais específicos
* Falta de exemplos → resolvido pedindo código prático
* Código difícil → resolvido pedindo explicação linha a linha
* Conteúdo desorganizado → resolvido pedindo estrutura (guia passo a passo)
* Comparações superficiais → resolvido com tabelas e casos de uso

> 💡 **Aprendizado-chave:** a qualidade da resposta depende diretamente da qualidade do prompt.

---

### 🔁 Prompts Reutilizáveis

```text
Explique [TEMA] de forma simples e depois evolua para técnico com exemplos.
```

```text
Explique [CONCEITO] com exemplos em Python e código comentado.
```

```text
Compare [TECNOLOGIA A] e [TECNOLOGIA B] com vantagens e casos de uso.
```

```text
Crie um guia passo a passo sobre [TEMA].
```

```text
Liste erros comuns ao trabalhar com [TEMA].
```

---

## 📘 Miniguia de Estudo

### 🧩 O que é uma API?

Uma API é uma interface que permite a comunicação entre sistemas.

> 🧠 Analogia: funciona como um garçom que leva pedidos (requisições) e traz respostas.

---

### 🌐 HTTP (Protocolo)

* GET → buscar dados
* POST → criar
* PUT → atualizar
* DELETE → remover

---

### 🔄 JSON (Formato)

```json
{
  "nome": "Eduardo",
  "idade": 25
}
```

---

### 🧱 REST (Arquitetura)

* Recursos com URLs únicas
* Uso de métodos HTTP
* Comunicação stateless

---

### 🧪 Consumindo APIs com Python

#### GET

```python
import requests

response = requests.get("https://api.exemplo.com/items/1")
print(response.json())
```

#### POST

```python
import requests

data = {"name": "Produto", "price": 50}

response = requests.post(
    "https://api.exemplo.com/items/",
    json=data
)

print(response.status_code)
```

---

### 🏗️ Criando API com FastAPI

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "API funcionando"}
```

Rodar:

```bash
fastapi dev main.py
```

---

### 🧠 Boas Práticas

* Tipagem com Python
* Validação com Pydantic
* Tratamento de erros (`HTTPException`)
* Organização com `APIRouter`
* Uso correto de status HTTP

---

### ⚖️ Comparação de APIs

| Tipo    | Uso                    |
| ------- | ---------------------- |
| REST    | Simples e escalável    |
| GraphQL | Flexível para frontend |
| SOAP    | Rigoroso (legado)      |

---

## 📖 Glossário

* API → Interface entre sistemas
* Endpoint → URL da API
* Request → Requisição
* Response → Resposta
* JSON → Formato de dados
* REST → Arquitetura
* FastAPI → Framework Python

---

## 🚀 Conclusão

Este projeto demonstrou como a Inteligência Artificial pode ser utilizada como uma poderosa ferramenta de aprendizado, permitindo:

* Acelerar a aquisição de conhecimento
* Explorar conceitos técnicos de forma progressiva
* Construir material estruturado e reutilizável

---

## 🛠️ Tecnologias Utilizadas

* Python
* FastAPI
* Requests
* NotebookLM [Clique aqui para acessar o Notebook](https://notebooklm.google.com/notebook/2d76623f-164b-46f9-b672-6269ad6f5a6c)
* Inteligência Artificial (LLMs)

---

## 💡 Autor

Desenvolvido por **Eduardo Dias**
Como parte de estudos em desenvolvimento backend e Inteligência Artificial aplicada.

---

## ⭐ Destaque

> Este projeto não é apenas sobre APIs — é sobre **aprender melhor usando IA**.
