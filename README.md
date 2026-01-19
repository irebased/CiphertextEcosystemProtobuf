# CiphertextEcosystem Protobuf

This repository hosts the protobuf definition for the Ciphertext object. The motivations for this can be found below:

## Background

Our efforts to solve the remaining unsolved BOIII ciphers were successful upon the solve of the final GK cipher. Now, we are onto the final 11 ciphers, 10 of which are nowhere near a solution. Building a large set of tools that can interface with one another will be an important aspect of our approach moving forward.

## Principles

The toolset must focus on these principles:

- Interoperability: Consistent interfaces allow simple interactions between tools.
- Extensibility: The tools and their interfaces can be extended to support additional inputs, outputs, and functionality.
- Accuracy: The tools have a clear specification and explanation of how they work, and are thoroughly tested.
- Optimality: The tools use optimized algorithms for search and sort where possible, to ensure any aggregate tooling that utilizes a tool from this ecosystem will not experience bottlenecks.
- Single responsibility: Tools are focused on one function or domain, and do not try to incorporate too much functionality.
- Accessibility: Tools are open-source and published to code platforms (GitHub) and/or registries (npm, PyPI, etc.). Tools have extensive documentation via README.md, as this can help LLMs understand how to use our tools.
- Cost: Given this is just a hobby, the cost of running these tools should be as low as possible, if not free.

## Tool types

There are two main groups of tools that exist for our use-case. These groups should be considered when deciding how to implement tools.

### Brute force

Group 1 consists of brute-forcing tools. These tools will search a large space for expected outputs, and typically filters the outputs by some rule set.

### Analysis

Group 2 consists of analysis tools. These tools are focused on taking in data and attempting to visualize formulas to extract potential patterns, possibly revealing details about encryption techniques.

## Programming Language Support

Interoperability of our tools is limited partially by which language we choose to implement them in. For example, implementing tools in JavaScript or TypeScript is useful for building client-side webapps (typically hosted for free) which are highly accessible for the general public to plug-and-play. However, the browser is not optimized for brute-force operations. These are better suited for execution on a dedicated computer and a fast programming language. Backend programming languages are useful but also have a learning curve that could turn away novice programmers. Python is a decent language, as is Golang, but something like C, C++, or Rust would be overkill. For this reason, please follow the interoperability standards for programming languages:

1. Prefer "backend languages" (Python, Golang, Rust, etc.) for brute force tools, as they are far more efficient at running a large number of operations.
2. Prefer "frontend languages" (JavaScript/TypeScript, Python) for analysis tools, as these will enable client-side webapps to be built, maximizing accessibility for non-technical participants.
3. Prefer Python or JavaScript/TypeScript as a first-option, as these are the most popular languages and have the best performance with LLM coding assistants (we have a lot of vibe coders, few engineers).
4. For those who choose to build with other backend languages such as Golang, Rust, C++, etc., please implement your interface as a CLI. It would be even better if you maintained a Python client which contained a compiled version of your tool and used `subprocess.run` to execute cli commands. This will ensure that Python tools can interface with your tool. This may be possible with JavaScript or TypeScript as well, or perhaps via WebAssembly.

In short: use Python or JS/TS. Advanced programmers, feel free to build in other languages as long as you can provide a Python/JS client wrapper.

## Interface modeling

The most important factor in our interoperability is modeling the ciphertext itself. All other inputs may be specified as part of tool spec, but this common interface is something we can all adhere to. This repository hosts the Ciphertext model in model/ciphertext.proto.

This extensible model focuses on transmitting the data as bytes with metadata attached to inform the next tool on how to encode (or decode) the data. The model is designed to have an extensible metadata shape. The above model uses protobuf modeling, as protobuf is a language-agnostic way to build a model and generate/distribute the models to many programming languages while having a single source of truth for model implementation. Version control will be important for a distributed tooling system here if the model changes are not backwards compatible. Because of this, any model changes must come with version tagging and new fields should be marked as optional where possible.

## Accuracy

All tools must have unit tests showcasing a wide variety of testing scenarios to prove the tool is working as expected. Without tests, we can't say for sure the system was tested exhaustively to ensure accuracy. Happy path testing is sufficient, but it is nice to have fault-tolerant tooling as well. Given the ecosystem is open-source by design, fault-tolerance can be a community effort.

## Small tools, big impact

The basic philosophy of this effort is that all great things are made up of atoms, and code is no different. Tools should focus on being really good at one thing. Modularity will allow us to construct aggregate utilities out of our toolset. Feel free to build an end-to-end workflow, but built it in reusable parts that can be vended for reuse in case the end-to-end workflow you build does not pan out and result in a solution. Starting from scratch is expensive, let's reuse those parts.