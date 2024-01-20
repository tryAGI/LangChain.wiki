`Scroll to the end of the page if you just want the code`

# Introduction
So you are ready for the, probably, most hyped scenario of LLM usage - ask questions to your documents. If you want to look cool - you can call it Retrieval-Augmented Generation. Or just RAG.

The principle is actually quite simple:
- Take your document and split it into small pieces of text
- Convert every piece into array(or vector for additional coolness) using LLM's embeddings. Each vector will represent the main idea of text piece it generated from. You also may want to save these pairs of vectors and pieces somewhere to use later.
- Convert question you want to ask into similar vector using the same LLM's embeddings.
- Find several text pieces that are closest to your question using Euclidean distance.
- Ask LLM to answer your question using text pieces you just found
- ???
- PROFIT!

In this tutorial we will try to ask questions about the book `Harry Potter and the Philosopher's stone`.

# Embeddings are not free

Unfortunately there is no llama models that is designed to generate embeddings. All of llama models are capable of generating them, but usually you can't use them for RAG.

So this time we will use OpenAI API to generate embeddings. So you woul need [OpenAI key](https://platform.openai.com/api-keys) for this tutorial.

It costed me around 1 cent to generate embeddings for the entire book.

**_If you know a way to generate good embeddings with local models - please, let us know in our discord_**

# Setup
Create new console app and add nuget packages(dont forget prerelease checkbox):
```
LangChain.Core
LangChain.Providers.OpenAI
LangChain.Providers.Ollama
LangChain.Databases.Sqlite
LangChain.Sources.Pdf
```
I will be using Ollama in this tutorial to run local mistral model. But you can use any other model or provider. The chain will stay the same.
You also can google `Harry Potter and the Philosopher's stone` pdf or use any other pdf document.

# Preparing models

Lets prepare our embeddings:

```csharp
// prepare OpenAI embedding model
var apiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
var embeddings = new Gpt35TurboModel(apiKey);
```
You can assing your API key directly in code insted of environment variable.

Now Ollama model:
```csharp
// prepare Ollama with mistral model
var model = new OllamaLanguageModelInstruction("mistral:latest",options:new OllamaLanguageModelOptions()
{
    Stop = new string[] { "\n" },
    Temperature = 0.0f,
});

// to see what is happening
model.PromptSent += Console.Write;
model.TokenGenerated += Console.Write;
```
We would be able to see what model gets and what generates.

# Preparing source

Also straight forward(I used this [pdf](https://canonburyprimaryschool.co.uk/wp-content/uploads/2016/01/Joanne-K.-Rowling-Harry-Potter-Book-1-Harry-Potter-and-the-Philosophers-Stone-EnglishOnlineClub.com_.pdf)):
```csharp

PdfPigPdfSource pdfSource = new PdfPigPdfSource("Harry-Potter-Book-1.pdf");
var documents = await pdfSource.LoadAsync();

```
Here we are opening PDF file and loading all pages from it as separate documents.

# Indexing

Now is the fun part. We need to generate embeddings our documents. We can't use entire pages of the book because they may contain too much unrelated information. So we split each page into small chunks using RecursiveCharacterTextSplitter

```csharp
TextSplitter textSplitter = new RecursiveCharacterTextSplitter(chunkSize: 200, chunkOverlap: 50);
```

To pick chunk size you need to estimate how much information would be required to answer the questions that would be asked in future. 200-500 characters is good for stories without complex sequence of actions.

To pick overlap you need to estimate the size ot the smallest piece of information. It may happen that one chunk ends with `Ron's hair` and the other one starts with `is red`. So embeddings will not be generated propperly. With overlap the end of the first chunk will appear in the begining of the other, eliminating the problem.

Now let's finally create our index. We will be using SQLite for index storage.
```csharp
if (!System.IO.File.Exists("vectors.db"))
    await SQLiteVectorStore.CreateIndexFromDocuments(embeddings, documents, "vectors.db", "vectors",textSplitter: textSplitter);

var vectorStore = new SQLiteVectorStore("vectors.db", "vectors",embeddings);
var index = new VectorStoreIndexWrapper(vectorStore);
```

Here we are creating index only once and saving it into file called "vectors.db", then we creating index wrapper to be able to query documents.

# Building the chain

## Prompt

Every good chain start with a specially crafted prompt. For our task we will use this one. But it's not written in stone. You can change it as you like.

```csharp
string promptText =
    @"Use the following pieces of context to answer the question at the end. If the answer is not in context then just say that you don't know, don't try to make up an answer. Keep the answer as short as possible.

{context}

Question: {question}
Helpful Answer:";
```

Inside of the prompt we have 2 placeholders: `context` and `question`. They will be filled with chain.

## Chain

The chain consists of several steps:

Add
```csharp
using static LangChain.Chains.Chain;
```
to your usings.

```csharp
var chain =
    Set("Who was drinking a unicorn blood?", outputKey: "question")                     // set the question
    | RetrieveDocuments(index, inputKey: "question", outputKey: "documents", amount: 5) // take 5 most similar documents
    | StuffDocuments(inputKey: "documents", outputKey: "context")                       // combine documents together and put them into context
    | Template(promptText)                                                              // replace context and question in the prompt with their values
    | LLM(model);                                                                       // send the result to the language model

var res=await chain.Run("text");                                                        // get chain result
```

We are done! Since we are using debug output, we don't need to print res variable.

# Example question

```
Use the following pieces of context to answer the question at the end. If the answer is not in context then just say that you don't know, don't try to make up an answer. Keep the answer as short as possible.

and began to drink its blood. 'AAAAAAAAAAARGH!' Malfoy let out a terrible scream and bolted - so did Fang. The hooded figure raised its head and looked right at Harry - unicorn blood was dribbling

close by. There were still spots of unicorn blood here and there along the winding path.

is because it is a monstrous thing, to slay a unicorn,' said Firenze. 'Only one who has nothing to lose, and everything to gain, would commit such a crime. The blood of a unicorn will keep you alive,

beast. Harry, Malfoy and Fang stood transfixed. The cloaked figure reached the uni-corn, it lowered its head over the wound in the animal's side, and began to drink its blood. 'AAAAAAAAAAARGH!'

light breeze lifted their hair as they looked into the Forest. 'Look there,' said Hagrid, 'see that stuff shinin' on the ground? Silvery stuff? That's unicorn blood. There's a unicorn in there bin

Question: Who was drinking a unicorn blood?
Helpful Answer: The hooded figure was drinking a unicorn's blood.
```

As you can see, every piece of context is mentioning unicorn blood. In the first piece the hooded figure is mentioned. So mistral takes this as an answer to our question.

Now go and try to ask your own questions!)

# Complete code

```csharp
using LangChain.Base;
using LangChain.Databases;
using LangChain.Indexes;
using LangChain.Providers;
using LangChain.Providers.OpenAI;
using LangChain.Sources;
using LangChain.TextSplitters;
using static LangChain.Chains.Chain;

// prepare OpenAI embedding model
var apiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
var embeddings = new OpenAiModel(apiKey, "text-embedding-ada-002");


// prepare Ollama with mistral model
var model = new OllamaLanguageModelInstruction("mistral:latest",options:new OllamaLanguageModelOptions()
{
    Stop = new string[] { "\n" },
    Temperature = 0.0f,
});

// to see what is happening
model.PromptSent += Console.Write;
model.TokenGenerated += Console.Write;




PdfPigPdfSource pdfSource = new PdfPigPdfSource("E:\\AI\\Datasets\\Books\\Harry-Potter-Book-1.pdf");
var documents = await pdfSource.LoadAsync();

TextSplitter textSplitter = new RecursiveCharacterTextSplitter(chunkSize: 200, chunkOverlap: 50);

if (!System.IO.File.Exists("vectors.db"))
    await SQLiteVectorStore.CreateIndexFromDocuments(embeddings, documents, "vectors.db", "vectors",textSplitter: textSplitter);

var vectorStore = new SQLiteVectorStore("vectors.db", "vectors",embeddings);
var index = new VectorStoreIndexWrapper(vectorStore);

string promptText =
    @"Use the following pieces of context to answer the question at the end. If the answer is not in context then just say that you don't know, don't try to make up an answer. Keep the answer as short as possible.

{context}

Question: {question}
Helpful Answer:";


var chain =
    Set("Who was drinking a unicorn blood?", outputKey: "question")                     // set the question
    | RetrieveDocuments(index, inputKey: "question", outputKey: "documents", amount: 5) // take 5 most similar documents
    | StuffDocuments(inputKey: "documents", outputKey: "context")                       // combine documents together and put them into context
    | Template(promptText)                                                              // replace context and question in the prompt with their values
    | LLM(model);                                                                       // send the result to the language model

var res=await chain.Run("text");                                                        // get chain result
```