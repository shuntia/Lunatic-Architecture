# This is the note that writes down general information of the project.

## Values of this project

- Let plugins be as free as possible.
- Make everything as Lightweight as possible.
- Never make it crash.
- Make everything recoverable.
- Open-Source plugins are encouraged, but not enforced.
- The project has an Apache 2.0 License.
- It shall be as cross-platform as possible.
- It shall be easy to translate.

## General Specifications

- The CORE is written in pure Rust.
- Plugins can be written in any  language that can expose C ABIs and can call C functions.
- Any component can be completely replaced except for CORE.
	- Some plugins may require the recompilation of Lunatic-Core.
- The CORE utilizes the `tokio` asynchronous runtime.
- For other specifications of the other components, go take a look at the individual docs for them.

## General coding principles

- Comment `unsafe` blocks as much as possible
- Run clippy before pushing as much as possible
	- Use `#[expect(...)]` if you absolutely need to.


## Roadmap

- Make it easy to develop plugins by separating Lunatic-Core and Lunatic-Lib.
- Implement WASM runtime by perhaps utilizing https://extism.org/
- 