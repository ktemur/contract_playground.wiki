
Go-ethereum has a CLI tool called abigen. It accepts an ABI or Solidity file and generates a typed Go/Java/Objective-C wrapper.
Other tools : **Typechain, Soltsice**

The problems start to arise when you need to customize the generated code (e.g add custom assertions, logging, gas estimates, transaction defaults, etc...). The template is hardcoded in the go-ethereum monorepo and the only way to change it is to fork go-ethereum.

**@0x/abi-gen:**
ABI to TypeScript generator , type safe ..

[0x abi gen github ..](https://github.com/0xProject/0x-monorepo/tree/development/packages/abi-gen)

**0x@abi-gen :** Takes the best of each of these packages and to make one that was much more flexible. Goal is to make a package that allows anyone to fully customize the templates used to generate the TS code. abi-gen uses handlebars as it’s primary templating language and allows you to write any arbitrary template. This gives you an enormous amount of flexibility about how the generated code will look and what it will be able to do. Custom error handlers, logging, assertions, gas estimates, transaction defaults, user confirmations, you name it! And if you don’t need any of these — just drop them from your template and you’ll have a smaller bundle size.