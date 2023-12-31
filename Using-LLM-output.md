# Setup
We will take the code from [[Getting started]] tutorial as our starting point.
```csharp
using LangChain.Chains;
using LangChain.Providers.Downloader;
using LangChain.Providers.LLamaSharp;


// get model path
var modelPath = await HuggingFaceModelDownloader.Instance.GetModel("TheBloke/Thespis-13B-v0.5-GGUF", "thespis-13b-v0.5.Q2_K.gguf", "main");

// load model
var model = LLamaSharpModelInstruction.FromPath(modelPath);
model.PromptSent += Console.Write;
model.TokenGenerated += Console.Write;


// building a chain
var prompt = @"
You are an AI assistant that greets the world.
World: Hello, Assistant!
Assistant:";

var chain = 
    Chain.Set(prompt, outputKey:"prompt")
    | Chain.LLM(model, inputKey:"prompt");

chain.Run().Wait();
```

# Getting the chain output

Almost every possible link in a chain are having having at least one input and output.

Look here:
```charp
var chain = 
    Chain.Set(prompt, outputKey:"prompt")  // outputKey set to "prompt"
    | Chain.LLM(model, inputKey:"prompt"); // inputKey set to "prompt"
```

This means that, after link `Set` get executed, we are storring it's result into "prompt" variable inside of chain context.
In it's turn, link `LLM` gets "prompt" variable from chain context and uses it's as input.

`LLM` link also has output key argument. Let's use it to save the result of llm.

```csharp
| Chain.LLM(model, inputKey:"prompt", outputKey: "result");
```

Now the `LLM` link saves it's result into "result" variable inside of chain context. But how do we extract it from there?

`chain.Run()` method has an optional argument "resultKey". This allows you to specify variable inside of chain context to return as a result.

```csharp
var result = await chain.Run("result");
```

# Complete code and result
```csharp
using LangChain.Chains;
using LangChain.Providers.Downloader;
using LangChain.Providers.LLamaSharp;


// get model path
var modelPath = await HuggingFaceModelDownloader.Instance.GetModel("TheBloke/Thespis-13B-v0.5-GGUF", "thespis-13b-v0.5.Q2_K.gguf", "main");

// load model
var model = LLamaSharpModelInstruction.FromPath(modelPath);
// we don't need to use debug in this tutorial
//model.PromptSent += Console.Write;
//model.TokenGenerated += Console.Write;


// building a chain
var prompt = @"
You are an AI assistant that greets the world.
World: Hello, Assistant!
Assistant:";

var chain = 
    Chain.Set(prompt, outputKey:"prompt")
    | Chain.LLM(model, inputKey:"prompt", outputKey: "result");

var result = await chain.Run("result");
Console.WriteLine("---");
Console.WriteLine(result);
Console.WriteLine("---");
```

Output:
```
---
Hello, World! How can I help you today?
---
```

Keep in mind that the output would not be instant. LLM needs some time to generate all the tokens for the result.