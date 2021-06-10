# Client

A client for interacting with the OpenAI API.

``` swift
public final class Client 
```

## Initializers

### `init(apiKey:organization:)`

Creates a new client with a provided API key and optional organization.

``` swift
public init(apiKey: String, organization: String? = nil) 
```

> 

#### Parameters

  - apiKey: An OpenAI API key.
  - organization: The organization associated with the provided API key.

## Methods

### `engines(completion:)`

Lists the currently available engines, and
provides basic information about each one such as the owner and availability.

``` swift
public func engines(completion: @escaping (Result<[Engine], Swift.Error>) -> Void) 
```

``` 
GET https://api.openai.com/v1/engines
```

> 

#### Parameters

  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `engine(id:completion:)`

Retrieves an engine instance, providing basic information about the engine
such as the owner and availability.

``` swift
public func engine(id: Engine.ID,
                       completion: @escaping (Result<Engine, Swift.Error>) -> Void)
```

``` 
GET https://api.openai.com/v1/engines/{engine_id}
```

> 

#### Parameters

  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `completions(engine:prompt:sampling:numberOfTokens:numberOfCompletions:echo:stop:presencePenalty:frequencyPenalty:bestOf:completion:)`

Creates a new completion for the provided prompt and parameters.

``` swift
public func completions(engine id: Engine.ID,
                            prompt: String? = nil,
                            sampling: Sampling? = nil,
                            numberOfTokens: PartialRangeThrough<Int>? = nil,
                            numberOfCompletions: Int? = nil,
                            echo: Bool? = nil,
                            stop: [String]? = nil,
                            presencePenalty: Double? = nil,
                            frequencyPenalty: Double? = nil,
                            bestOf: Int? = nil,
                            completion: @escaping (Result<[Completion], Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/engines/{engine_id}/completions
```

> 

> 

#### Parameters

  - engine: The engine to use for this request.
  - prompt: The prompt(s) to generate completions for.
  - sampling: The sampling to use for generating completions.
  - numberOfTokens: A partially bounded range of tokens to generate. Requests can use up to 2048 tokens shared between prompt and completion. (One token is roughly 4 characters for normal
  - numberOfCompletions: The number of completions to generate.
  - echo: Echo back the prompt in addition to the completion.
  - stop: Up to 4 sequences where the API will stop generating further tokens. The returned text will not contain the stop sequence.
  - presencePenalty: Number between 0 and 1 that penalizes new tokens based on whether they appear in the text so far. Increases the model's likelihood to talk about new topics.
  - frequencyPenalty: Number between 0 and 1 that penalizes new tokens based on their existing frequency in the text so far. Decreases the model's likelihood to repeat the same line verbatim.
  - bestOf: Generates a given number of completions server-side and returns the "best" (the one with the lowest log probability per token). Must be greater than `numberOfCompletions`, if both are specified. When used with `numberOfCompletions`, this parameter controls the number of candidate completions and `numberOfCompletions` specifies how many to return.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `search(engine:documents:query:completion:)`

Create search with a list of documents.

``` swift
public func search(engine id: Engine.ID,
                       documents: [String],
                       query: String,
                       completion: @escaping (Result<[SearchResult], Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/engines/{engine_id}/search
```

The search endpoint computes similarity scores between provided query and documents.
Documents can be passed directly to the API if there are no more than 200 of them.

To go beyond the 200 document limit,
documents can be processed offline and then used for efficient retrieval at query time.
When file is set, the search endpoint searches over all the documents in the given file
and returns up to the max\_rerank number of documents.
These documents will be returned along with their search scores.

The similarity score is a positive score that usually ranges from 0 to 300
(but can sometimes go higher),
where a score above 200 usually means the document is semantically similar to the query.

> 

#### Parameters

  - engine: The engine to use for this request.
  - documents: Up to 200 documents to search over, provided as a list of strings. The maximum document length (in tokens) is 2034 minus the number of tokens in the query.
  - query: Query to search against the documents.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `search(engine:file:query:numberOfDocuments:includeMetadata:completion:)`

Create search with a list of documents.

``` swift
public func search(engine id: Engine.ID,
                       file: String,
                       query: String,
                       numberOfDocuments: PartialRangeThrough<Int>? = nil,
                       includeMetadata: Bool? = nil,
                       completion: @escaping (Result<[SearchResult], Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/engines/{engine_id}/search
```

The search endpoint computes similarity scores between provided query and documents.
Documents can be passed directly to the API if there are no more than 200 of them.

To go beyond the 200 document limit,
documents can be processed offline and then used for efficient retrieval at query time.
When file is set, the search endpoint searches over all the documents in the given file
and returns up to the max\_rerank number of documents.
These documents will be returned along with their search scores.

The similarity score is a positive score that usually ranges from 0 to 300
(but can sometimes go higher),
where a score above 200 usually means the document is semantically similar to the query.

> 

#### Parameters

  - engine: The engine to use for this request.
  - file: The ID of an uploaded file that contains documents to search over.
  - query: Query to search against the documents.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `classify(engine:query:examples:labels:searchEngine:temperature:numberOfExamples:includeLogProbabilities:includePrompt:completion:)`

Create classification.

``` swift
public func classify(engine id: Engine.ID,
                         query: String,
                         examples: [(String, label: String)],
                         labels: [String]? = nil,
                         searchEngine: Engine.ID? = nil,
                         temperature: Double? = nil,
                         numberOfExamples: PartialRangeThrough<Int>? = nil,
                         includeLogProbabilities: Int? = nil,
                         includePrompt: Bool? = nil,
                         completion: @escaping (Result<Classification, Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/classifications
```

Classifies the specified query using provided examples.

The endpoint first searches over the labeled examples
to select the ones most relevant for the particular query.
Then, the relevant examples are combined with the query
to construct a prompt to produce the final label via the completions endpoint.

Labeled examples can be provided via an uploaded file,
or explicitly listed in the request using the examples parameter
for quick tests and small scale use cases.

> 

#### Parameters

  - engine: The engine to use for this request.
  - query: Query to be classified.
  - examples: A list of examples with labels. All the label strings will be normalized to be capitalized.
  - labels: The set of categories being classified. If not specified, candidate labels will be automatically collected from the examples you provide. All the label strings will be normalized to be capitalized.
  - searchEngine: The engine to use for Search.
  - temperature: What sampling temperature to use. Higher values mean the model will take more risks. Try 0.9 for more creative applications, and 0 (argmax sampling) for ones with a well-defined answer.
  - includingLogProbabilities: Include the log probabilities on the logprobs most likely tokens, as well the chosen tokens. For example, if logprobs is 10, the API will return a list of the 10 most likely tokens. The API will always return the logprob of the sampled token, so there may be up to logprobs+1 elements in the response.
  - includePrompt: Whether to include the original prompt in the response. This is mainly useful for debugging purposes.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `classify(engine:query:file:labels:searchEngine:temperature:numberOfExamples:includingLogProbabilities:includePrompt:includeMetadata:completion:)`

Create classification.

``` swift
public func classify(engine id: Engine.ID,
                         query: String,
                         file: File.ID,
                         labels: [String]? = nil,
                         searchEngine: Engine.ID? = nil,
                         temperature: Double? = nil,
                         numberOfExamples: PartialRangeThrough<Int>? = nil,
                         includingLogProbabilities logProbabilities: Int? = nil,
                         includePrompt: Bool? = nil,
                         includeMetadata: Bool? = nil,
                         completion: @escaping (Result<Classification, Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/classifications
```

Classifies the specified query using provided examples.

The endpoint first searches over the labeled examples
to select the ones most relevant for the particular query.
Then, the relevant examples are combined with the query
to construct a prompt to produce the final label via the completions endpoint.

Labeled examples can be provided via an uploaded file,
or explicitly listed in the request using the examples parameter
for quick tests and small scale use cases.

> 

#### Parameters

  - engine: The engine to use for this request.
  - query: Query to be classified.
  - file: The ID of the uploaded file that contains training examples. See upload file for how to upload a file of the desired format and purpose.
  - labels: The set of categories being classified. If not specified, candidate labels will be automatically collected from the examples you provide. All the label strings will be normalized to be capitalized.
  - searchEngine: The engine to use for Search.
  - temperature: What sampling temperature to use. Higher values mean the model will take more risks. Try 0.9 for more creative applications, and 0 (argmax sampling) for ones with a well-defined answer.
  - numberOfExamples: The maximum number of examples to be ranked by Search when using file. Setting it to a higher value leads to improved accuracy but with increased latency and cost.
  - includingLogProbabilities: Include the log probabilities on the logprobs most likely tokens, as well the chosen tokens. For example, if logprobs is 10, the API will return a list of the 10 most likely tokens. The API will always return the logprob of the sampled token, so there may be up to logprobs+1 elements in the response.
  - includePrompt: Whether to include the original prompt in the response. This is mainly useful for debugging purposes.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `answer(engine:question:examples:documents:searchEngine:temperature:stop:numberOfDocuments:numberOfTokens:numberOfAnswers:includingLogProbabilities:includePrompt:includeMetadata:completion:)`

Answers the specified question using the provided documents and examples.

``` swift
public func answer(engine id: Engine.ID,
                       question: String,
                       examples: (context: String, [(question: String, answer: String)]),
                       documents: [String],
                       searchEngine: Engine.ID,
                       temperature: Double? = nil,
                       stop: [String]? = nil,
                       numberOfDocuments: PartialRangeThrough<Int>? = nil,
                       numberOfTokens: PartialRangeThrough<Int>? = nil,
                       numberOfAnswers: Int? = nil,
                       includingLogProbabilities logProbabilities: Int? = nil,
                       includePrompt: Bool? = nil,
                       includeMetadata: Bool? = nil,
                       completion: @escaping (Result<Answers, Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/answers
```

The endpoint first searches over provided documents or files to find relevant context.
The relevant context is combined with the provided examples and question
to create the prompt for completion.

> 

#### Parameters

  - engine: The engine to use for this request.
  - question: Question to get answered.
  - examples: List of (question, answer) pairs that will help steer the model towards the tone and answer format you'd like. We recommend adding 2 to 3 examples.
  - file: The ID of an uploaded file that contains documents to search over.
  - searchEngine: The engine to use for Search.
  - temperature: What sampling temperature to use. Higher values mean the model will take more risks and value 0 (argmax sampling) works better for scenarios with a well-defined answer.
  - stop: Up to 4 sequences where the API will stop generating further tokens. The returned text will not contain the stop sequence.
  - numberOfDocuments: The maximum number of documents to be ranked by Search when using file. Setting it to a higher value leads to improved accuracy but with increased latency and cost.
  - numberOfTokens: The maximum number of tokens allowed for the generated answer.
  - numberOfAnswers: How many answers to generate for each question.
  - includingLogProbabilities: Include the log probabilities on the logprobs most likely tokens, as well the chosen tokens. For example, if logprobs is 10, the API will return a list of the 10 most likely tokens. The API will always return the logprob of the sampled token, so there may be up to logprobs+1 elements in the response.
  - includePrompt: If set to true, the returned JSON will include a "prompt" field containing the final prompt that was used to request a completion. This is mainly useful for debugging purposes.
  - includeMetadata: A special boolean flag for showing metadata. If set to true, each document entry in the returned JSON will contain a "metadata" field.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `answer(engine:question:examples:file:searchEngine:temperature:stop:numberOfDocuments:numberOfTokens:numberOfAnswers:includingLogProbabilities:includePrompt:includeMetadata:completion:)`

Answers the specified question using the provided file and examples.

``` swift
public func answer(engine id: Engine.ID,
                       question: String,
                       examples: (context: String, [(question: String, answer: String)]),
                       file: File.ID,
                       searchEngine: Engine.ID,
                       temperature: Double? = nil,
                       stop: [String]? = nil,
                       numberOfDocuments: PartialRangeThrough<Int>? = nil,
                       numberOfTokens: PartialRangeThrough<Int>? = nil,
                       numberOfAnswers: Int? = nil,
                       includingLogProbabilities logProbabilities: Int? = nil,
                       includePrompt: Bool? = nil,
                       includeMetadata: Bool? = nil,
                       completion: @escaping (Result<Answers, Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/answers
```

The endpoint first searches over provided documents or files to find relevant context.
The relevant context is combined with the provided examples and question
to create the prompt for completion.

> 

#### Parameters

  - engine: The engine to use for this request.
  - question: Question to get answered.
  - examples: List of (question, answer) pairs that will help steer the model towards the tone and answer format you'd like. We recommend adding 2 to 3 examples.
  - documents: List of documents from which the answer for the question should be derived. If this is an empty list, the question will be answered based on the question-answer examples.
  - searchEngine: The engine to use for Search.
  - temperature: What sampling temperature to use. Higher values mean the model will take more risks and value 0 (argmax sampling) works better for scenarios with a well-defined answer.
  - stop: Up to 4 sequences where the API will stop generating further tokens. The returned text will not contain the stop sequence.
  - numberOfDocuments: The maximum number of documents to be ranked by Search when using file. Setting it to a higher value leads to improved accuracy but with increased latency and cost.
  - numberOfTokens: The maximum number of tokens allowed for the generated answer.
  - numberOfAnswers: How many answers to generate for each question.
  - includingLogProbabilities: Include the log probabilities on the logprobs most likely tokens, as well the chosen tokens. For example, if logprobs is 10, the API will return a list of the 10 most likely tokens. The API will always return the logprob of the sampled token, so there may be up to logprobs+1 elements in the response.
  - includePrompt: If set to true, the returned JSON will include a "prompt" field containing the final prompt that was used to request a completion. This is mainly useful for debugging purposes.
  - includeMetadata: A special boolean flag for showing metadata. If set to true, each document entry in the returned JSON will contain a "metadata" field.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `files(completion:)`

Returns a list of files that belong to the user's organization.

``` swift
public func files(completion: @escaping (Result<[File], Swift.Error>) -> Void) 
```

``` 
GET https://api.openai.com/v1/files
```

> 

#### Parameters

  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `uploadFile(_:with:completion:)`

Upload a file that contains document(s) to be used across various endpoints/features.

``` swift
public func uploadFile(_ lines: [AnyEncodable],
                           with purpose: File.Purpose,
                           completion: @escaping (Result<File, Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/files
```

Currently, the size of all the files uploaded by one organization can be up to 1 GB.
Please contact us if you need to increase the storage limit.

> 

#### Parameters

  - lines: An array of objects to be encoded as JSON Lines.
  - purpose: The intended purpose of the uploaded documents.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `uploadFile(_:with:completion:)`

Upload a file that contains document(s) to be used across various endpoints/features.

``` swift
public func uploadFile(_ data: Data,
                           with purpose: File.Purpose,
                           completion: @escaping (Result<File, Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/files
```

Currently, the size of all the files uploaded by one organization can be up to 1 GB.
Please contact us if you need to increase the storage limit.

> 

#### Parameters

  - data: A data respresentation of a JSON Lines file.
  - purpose: The intended purpose of the uploaded documents.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `uploadFile(_:length:with:completion:)`

Upload a file that contains document(s) to be used across various endpoints/features.

``` swift
public func uploadFile(_ url: URL,
                           length: UInt64,
                           with purpose: File.Purpose,
                           completion: @escaping (Result<File, Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/files
```

Currently, the size of all the files uploaded by one organization can be up to 1 GB.
Please contact us if you need to increase the storage limit.

> 

#### Parameters

  - url: A URL to a JSON Lines file.
  - purpose: The intended purpose of the uploaded documents.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `uploadFile(_:length:with:completion:)`

Upload a file that contains document(s) to be used across various endpoints/features.

``` swift
public func uploadFile(_ stream: InputStream,
                           length: UInt64,
                           with purpose: File.Purpose,
                           completion: @escaping (Result<File, Swift.Error>) -> Void)
```

``` 
POST https://api.openai.com/v1/files
```

Currently, the size of all the files uploaded by one organization can be up to 1 GB.
Please contact us if you need to increase the storage limit.

> 

#### Parameters

  - stream: An input stream to a JSON Lines file.
  - purpose: The intended purpose of the uploaded documents.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `file(id:completion:)`

Returns information about a specific file.

``` swift
public func file(id: File.ID,
                     completion: @escaping (Result<File, Swift.Error>) -> Void)
```

``` 
GET https://api.openai.com/v1/files/{file_id}
```

> 

#### Parameters

  - id: The ID of the file to use for this request.
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.

### `deleteFile(id:completion:)`

Delete a file.

``` swift
public func deleteFile(id: File.ID,
                           completion: @escaping (Result<Void, Swift.Error>) -> Void)
```

``` 
DELETE https://api.openai.com/v1/files/{file_id}
```

Only owners of organizations can delete files currently.

> 

#### Parameters

  - id: The ID of the file to use for this request
  - completion: A closure to be called once the request finishes. The closure takes a single argument, the result of the request.
