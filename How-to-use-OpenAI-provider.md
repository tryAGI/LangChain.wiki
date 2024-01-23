```csharp
var model = new OpenAiModel("your_openAI_key", "gpt-3.5-turbo");

var chain =
    Set("Hello!")
    |LLM(model,outputKey:"text");

var result = await chain.Run("text");
Console.WriteLine(result); // Hello! How can I assist you today?
```