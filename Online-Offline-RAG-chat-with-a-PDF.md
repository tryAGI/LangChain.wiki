`Scroll to the end of the page if you just want the code`

# Introduction
This tutorial will help you setup a RAG (retrieval-augmented generation) application, where you can ask questions of a PDF document.

The principle behind RAG is simple.

First, you index the documents of interest:
- Split your document into smaller text snippets or chunkss
- Generate an embedding for each chunk.  An embedding is a vector (array of numbers) that encodes the semantic meaning of the text
- Save these embeddings into a special-purpose database, which enables similarity search

Second, you ask your question:
- Generate an embedding for the question text
- Perform a similarity search in your database using that embedding, which will return chunks that are semantically related to the question
- Pass the chunks and the question to the LLM, along with other prompt text for guidance
- Receive a nicely-worded response from the LLM that hopefully answers the question
- PROFIT!

In this tutorial we will try to ask questions about the book [Harry Potter and the Philosopher's Stone](https://canonburyprimaryschool.co.uk/wp-content/uploads/2016/01/Joanne-K.-Rowling-Harry-Potter-Book-1-Harry-Potter-and-the-Philosophers-Stone-EnglishOnlineClub.com_.pdf).

# Project
Create a new console application and add the following nuget packages.  (Use the pre-release checkbox.)
```
LangChain
LangChain.Providers.Ollama
LangChain.Databases.Sqlite
LangChain.Sources.Pdf
```
The code here assumes you are using .NET 8.

# Models

Lets configure the models.

## Embeddings
For embeddings, you can use either OpenAI (online) or Ollama (offline):

### OpenAI
To use this embedding model, you will need an API key from OpenAI.  This has non-zero cost.
```csharp
var apiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
var embeddingModel = new OpenAiEmbeddingModel(apiKey, "text-embedding-ada-002");
```

### Ollama
To use this embedding model, you will need an Ollama instance running.  This is free, assuming it is running locally--this code assumes it is available at https://localhost:11434.

```csharp
var embeddingModel = new OllamaLanguageModelEmbeddings("nomic-embed-text");
```
## Completion
For completion, you can again use either OpenAI (online) or Ollama (offline):

### OpenAI
To use this completion model, you will need an API key from OpenAI.  This will cost money to use, but likely pennies.
```csharp
var apiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
var completionModel = new OpenAiChatModel(apiKey, ChatModels.Gpt35Turbo);
```

### Ollama
To use this completion model, you will need an Ollama instance running.  This is free, assuming it is running locally--this code assumes it is available at https://localhost:11434.
```csharp
var completionModel = new OllamaLanguageModelInstruction(
    "mistral",
    options: new OllamaLanguageModelOptions
    {
        Stop = ["\n"],
        Temperature = 0.0f,
    });
```

We also configure some events on the completion model so that we can see what's happening behind the scenes.

```csharp
completionModel.PromptSent += (sender, e) => Console.Write(e);
completionModel.PartialResponseGenerated += (sender, e) => Console.Write(e);
```

# Indexing
First, specify the source to index.

```csharp
PdfPigPdfSource pdfSource = new PdfPigPdfSource(
    Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Desktop), "Harry-Potter-Book-1.pdf"));
```

Second, configure how to extract chunks from the bigger document.

```csharp
TextSplitter textSplitter = new RecursiveCharacterTextSplitter(chunkSize: 500, chunkOverlap: 200);
```

> To pick the chunk size, estimate how much information would be required to capture most passages you'd like to ask questions about.  Too many characters makes it difficult to capture semantic meaning, and too few characters means you are more likely to split up important points that are related. In general, 200-500 characters is good for stories without complex sequences of actions.
>
> To pick the chunk overlap you need to estimate the size of the smallest piece of information. It may happen that one chunk ends with `Ron's hair` and the other one starts with `is red`.In this case, an embedding would miss important context, and not be generated propperly. With overlap the end of the first chunk will appear in the begining of the other, eliminating the problem.

Third, configure the vector database.

```csharp
const string databaseFile = "vectors.db";
const string databaseTable = "vectors";
var vectorStore = new SQLiteVectorStore(databaseFile, databaseTable);
```

Fourth, if the database has not been created, perform the indexing.

```csharp
bool isNewDatabase = !File.Exists(databaseFile);
if (isNewDatabase)
{
    Console.WriteLine("Indexing document (may take a while on first run)");
    await VectorStoreIndexCreator.LoadAndSplitDocuments(vectorStore, embeddingModel, [pdfSource], textSplitter);
}
```

# Execution

Now we will put together the chain of actions that will run whenever we have questions about the document.

## Prompt

Chains require a specially-crafted prompt. For our task we will use the one below. Feel free to tweak this for your purposes.

```csharp
string promptText =
    """
    Use the following pieces of context to answer the question at the end. If the answer is not in context then just say that you don't know, don't try to make up an answer. Keep the answer as short as possible.

    {context}

    Question: {question}
    Helpful Answer:
    """;
```

Inside of the prompt we have 2 placeholders: `context` and `question`, which will be replaced during execution.

- question: The question asked by the user
- context: The document chunks that were found to be semantically related to the question being asked

## Chain

Now we can configure the chain of actions that should occur during execution.

```csharp
var chain =
    Set("Who was drinking unicorn blood?", outputKey: "question")       // set the question
    | RetrieveDocuments(
        vectorStore,
        embeddingModel,
        inputKey: "question",
        outputKey: "documents",
        amount: 5)                                                      // take 5 most similar documents
    | StuffDocuments(inputKey: "documents", outputKey: "context")       // combine documents together and put them into context
    | Template(promptText)                                              // replace context and question in the prompt with their values
    | LLM(completionModel);                                             // send the result to the language model

await chain.Run();                                                      // execute the chain
```

We are done! Since we previously registered for events on the completion model, the output will be printed automatically.

If you want to get the output in code, do it like this:

```csharp
// Execute the chain
var result = await chain.Run("text");

// Output the answer
Console.WriteLine();
Console.WriteLine($"Answer: {result?.Trim()}");
```

# Example

Here is an example execution output.

- The first paragraph is part of our prompt template.
- The next 5 paragraphs are semantically-related context.
- The "Question:" line shows the question we asked.
- The "Helpful Answer:" line shows how the completion model answered the question we asked.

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

As you can see, every piece of context is mentioning unicorn blood. In the first piece the hooded figure is mentioned. So the model takes this as an answer to our question.

Now go and try to ask your own questions!

# Code
Here is the complete code listing for the fully-offline (Ollama) case.

```csharp
using LangChain.Providers;
using LangChain.Providers.OpenAI;
using LangChain.Sources;
using LangChain.Splitters.Text;
using static LangChain.Chains.Chain;

// Database settings
const string databaseFile = "vectors.db";
const string databaseTable = "vectors";
bool isNewDatabase = !File.Exists(databaseFile);

// Configure models
var embeddingModel = new OllamaLanguageModelEmbeddings("nomic-embed-text");
var chatModel = new OllamaLanguageModelInstruction(
    "mistral",
    options: new OllamaLanguageModelOptions
    {
        Stop = ["\n"],
        Temperature = 0.0f,
    });

// Hooks to see internal processing
chatModel.PromptSent += (sender, e) => Console.Write(e);
chatModel.PartialResponseGenerated += (sender, e) => Console.Write(e);

// Point to the PDF we want to chat with
PdfPigPdfSource pdfSource = new PdfPigPdfSource(
    Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Desktop), "Harry-Potter-Book-1.pdf"));

// Configure how the document should be chunked up
TextSplitter textSplitter = new RecursiveCharacterTextSplitter(chunkSize: 500, chunkOverlap: 200);

// Configure and optionally initialize the vector database
var vectorStore = new SQLiteVectorStore(databaseFile, databaseTable);
if (isNewDatabase)
{
    Console.WriteLine("Indexing document (may take a while on first run)");
    await VectorStoreIndexCreator.LoadAndSplitDocuments(vectorStore, embeddingModel, [pdfSource], textSplitter);
}

// Configure the prompt template that will be sent to the model
string promptText =
    """
    Use the following pieces of context to answer the question at the end. If the answer is not in context then just say that you don't know, don't try to make up an answer. Keep the answer as short as possible.

    {context}

    Question: {question}
    Helpful Answer:
    """;

// Configure the chain
var chain =
    Set("Who was drinking unicorn blood?", outputKey: "question")       // set the question
    | RetrieveDocuments(
        vectorStore,
        embeddingModel,
        inputKey: "question",
        outputKey: "documents",
        amount: 5)                                                      // take 5 most similar documents
    | StuffDocuments(inputKey: "documents", outputKey: "context")       // combine documents together and put them into context
    | Template(promptText)                                              // replace context and question in the prompt with their values
    | LLM(chatModel);                                                   // send the result to the language model

// Execute the chain
var result = await chain.Run("text");                                   // get chain result

// Output the answer
Console.WriteLine();
Console.WriteLine($"Answer: {result?.Trim()}");
```