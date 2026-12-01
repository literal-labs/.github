# Literal Labs

Literal Labs builds AI that is small and fast enough to run on the hardware people already own. We write our own algorithms and train models with them on [ModelMill](https://www.literal-labs.ai/modelmill/), our platform for training, benchmarking and deploying them. Two technologies come out of that work: Whittle and Logic-Based Networks.

## Whittle

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/whittle-dark.png">
    <img src="images/whittle-light.png" width="720" alt="Whittle: a knife carving a W-shaped shaving from a block of model weights">
  </picture>
</p>

Whittle is a ModelMill capability and training process for making large models small and fast. It trains a new low-bit model from data and an existing neural network together, with the existing network as its teacher, at whatever precision the hardware suits: 8 or 4 bits, ternary or binary. Whittle 9B, the first model we have released with it, is a ternary vision-language model: every weight in its linear layers is -1, 0 or +1, and it reads text and images and writes text. It scores 97% of Qwen3.5 9B's average over 19 benchmarks from a model file a ninth of the size, and runs on an iPhone 18 Pro at 71 tokens a second.

It runs locally on three open runtimes:

| Repository | Runs Whittle 9B |
| --- | --- |
| [whittle-engine](https://github.com/literal-labs/whittle-engine) | on Apple silicon Macs and iPhones, with a command-line tool, an OpenAI-compatible server and a chat UI |
| [whittle-llama.cpp](https://github.com/literal-labs/whittle-llama.cpp) | in llama.cpp, on the CPU and on Apple's GPUs |
| [whittle-web](https://github.com/literal-labs/whittle-web) | in a browser tab on WebGPU, with nothing to install |

- [Try it in your browser](https://www.literal-labs.ai/demos/whittle/)
- [The model on Hugging Face](https://huggingface.co/literal-labs/whittle-9b)
- [Docs and quick starts](https://www.literal-labs.ai/docs/whittle/)
- [Launch post](https://www.literal-labs.ai/benchmarks/whittle-9b-ternary-llm.html) and [whitepaper](https://www.literal-labs.ai/benchmarks/whittle-9b-whitepaper.html)

Whittle 9B and its runtimes are released under the [Literal Labs Non-Production Licence (version 1.0)](https://www.literal-labs.ai/about/non-production-licence.html), for research, testing, non-commercial development and internal evaluation. For anything else, contact [service@literal-labs.ai](mailto:service@literal-labs.ai).

## Logic-Based Networks

[Logic-Based Networks](https://www.literal-labs.ai/logical-ai/) (LBNs) replace matrix multiplication with logic. A trained LBN is a set of propositional logic expressions, which makes it fast, frugal with energy and readable by people. LBNs suit structured data such as time series, sensor streams and tabular data, and they run on microcontrollers and CPUs without a GPU or other accelerator.

Our LBNs build on logic-based learning methods including [Tsetlin Machines](https://www.literal-labs.ai/tsetlin-machines/), which learn human-readable clauses with simple automata. We publish [benchmarks](https://www.literal-labs.ai/benchmarks/) as we go.

## About us

[Literal Labs](https://www.literal-labs.ai/) is a UK company. We started it to remove what holds AI back from real-world use: the energy it burns, what it costs to run, and the infrastructure it depends on.

## Work with us

We're hiring at every level: research scientists and research engineers; frontend, backend, full stack and embedded engineers; and DevOps and cloud infrastructure engineers. [See careers](https://www.literal-labs.ai/careers/?ref=github).
