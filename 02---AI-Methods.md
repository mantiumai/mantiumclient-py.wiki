Mantium currently supports language models from three AI providers, namely; `OpenAI`, `AI21`, `Cohere`, and an open-source `Mantium` model. These AI providers are have supported methods that are correlated to the tasks that these models support. 

The `ai_method` [endpoint](https://developer.mantiumai.com/reference/list_methods_v1_ai_methods__ai_provider__get) returns a list of supported `ai_method` for a provider. 

## Usage - List Methods

To get a list of `ai_method` using the client library includes using the `get_list` method of the `AiMethod` class, and it will return a list of all methods for a provider. The provider must be "openai", "cohere", "ai21", or "mantium"

## [Open AI Methods](https://beta.openai.com/docs/guides/completion) (`openai`)

**Open AI** provides [endpoints](https://beta.openai.com/docs/quickstart) to handle a variety of tasks, these endpoints are what we called **AI Methods**. These methods are; Completion, Classification, Search, Question Answering. 

### Code Example

```python
>>> from mantiumapi import AiMethod
>>> ai_methods = AiMethod.get_list("openai")
>>> print([method.name for method in ai_methods])
['answers', 'classifications', 'completion', 'search']
```

## Cohere Methods (`cohere`)
Cohere provides [endpoints](https://docs.cohere.ai/generate-reference#!) for text generation, classification, 

