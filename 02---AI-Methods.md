Mantium currently supports language models from three AI providers, namely; `OpenAI`, `AI21`, `Cohere`, and an open-source `Mantium` model. These AI providers are have supported methods that are correlated to the tasks that these models support. 

The `ai_method` [endpoint](https://developer.mantiumai.com/reference/list_methods_v1_ai_methods__ai_provider__get) returns a list of supported `ai_method` for a provider. 

## Usage - List Methods

To get a list of `ai_method` using the client library includes using the `get_list` method of the `AiMethods` class, and it will return a list of all methods for a provider. 

### Example

```python
>>> from mantiumapi import AiMethods
>>> ai_methods = AiMethods.get_list("openai")
>>> print([method.name for method in ai_methods])
['answers', 'classifications', 'completion', 'search']
```

