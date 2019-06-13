This is the official reference for the mGroupy programming language.
> Warning: This is incomplete.  
> Documenting everything takes a while.  
> See the GitHub issues for what is not documented in this.  
# Policy
simple and friendly
# Notation
| kind       | notation               |
|:----------:|:----------------------:|
| classes    | CamelCase              |
| constants  | UPPERCASE & snake_case |
| variables  | lowercase & snake_case |
| annotation | @annotation            |
# Dictionary
| word | meaning |
|:-:|:-:|
| IR | Intermediate Representation |
| AST | Abstract Syntax Tree |
# Contents
flowchart of processing mGroupy programs  
// .grp file
1. [Bundler](https://github.com/groupylang/mGroupy/wiki/Introduction#Contents#Bundler)
2. [Reformer](https://github.com/groupylang/mGroupy/wiki/Introduction#Contents#Reformer)
3. [Runtime](https://github.com/groupylang/mGroupy/wiki/Introduction#Contents#Runtime)
![](https://i.imgur.com/paMXhO4.png)  
## Bundler
| Content | Detail |
|:-:|:-:|
| [Lexical Analyzer](https://github.com/groupylang/mGroupy/wiki/Lexical-Analysis)* | `flex` |
| [Syntax Analyzer](https://github.com/groupylang/mGroupy/wiki/Syntax-Analysis)* | `bison` | 
| AST Builder*  | `IR = AST + namespace` |
| Linker  | `embed standard library & resolve dependency` |
## Reformer
| Content | Detail |
|:-:|:-:|
| Static Analyzer  | `infer type & check error` |
| Optimizer | `Optimize IR` |
## Runtime
| Content | Detail |
|:-:|:-:|
| Virtual Machine* | `interpret IR` |
| [JIT compiler](https://github.com/groupylang/mGroupy/wiki/LLVM) | `compile IR Just In Time` |
| Garbage Collector | `collect garbage & manage memory` |
| Runtime Library | `start up mGroupy` |