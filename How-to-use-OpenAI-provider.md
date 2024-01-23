To use models like GPT-3.5 or GPT-4 you would need OpenAI api key and model name.
```csharp
using LangChain.Providers.OpenAI;
using static LangChain.Chains.Chain;                  // to make chain links smaller

var model = new OpenAiModel("your_openAI_key", "gpt-3.5-turbo");

var chain =
     Set("Hello!", outputKey:"request")               // set context variable `request` to "Hello"
     |LLM(model,inputKey:"request",outputKey:"text"); // get text from context variable `request`, pass it to the model and put result into `text`

var result = await chain.Run("text");                 // execute chain and get `text` context variable
Console.WriteLine(result);
// Hello! How can I assist you today?
```

`inputKey` and `outputKey` here is more for understanding of what goes where. They have default values and can be omitted. Also there is classes like `Gpt35TurboModel` for simplicity.

So the code can be made even smaller:
```csharp
using LangChain.Providers.OpenAI;
using static LangChain.Chains.Chain;

var model = new Gpt35TurboModel("your_openAI_key");

var chain =
    Set("Hello!")
    |LLM(model);

Console.WriteLine(await chain.Run("text"));
```