---
author: Marcus Koen
title: Time for a new language. weebC.
---

# In the beginning God said: "weebC is the true programming language", and there was light.
First things first: General theory and scope.
# Phase 0

# What level programming language
Essentially we have 3 options:
1. Compiled -> bytecode -> VM
2. Native code
3. Interpreted AST walker

Due to my knowledge in reverse engineering, designing custom VM is the route I will take.

# Paradigm
1. I will be using an Imperative + Functional approach.
2. Explicit memory control

# Flavour
1. Keywords in slang
2. Types named after tropes
3. Compiler errors as ( I cannot believe I am actually doing this) anime tsundere insults

Keep in mind: Syntax is anime, but the semantics are deadly serious and non-negotiable.

# Phase 1
All the work is done on a seperate repository [here](https://github.com/MarcusKoen/weebC)
# Token Parsing
Essentially breaking up the code that was given to the compiler into "tokens" e.g:
```
int x=3;
```
```
becomes: ['i','n','t',...,'3',';']
```
# Lexical Analyzer
This is what actually does the token parsing. A few options are available.
1. Manually do string manipulation in language of choice (C++)
2. Lex generation
3. Flex/RE-Flex generation

Due to time constraints and depleting sanity I will for the moment be using a lexical generator.
This will be reworked in the future to a proper C++ lexical analyzer :D
Nevermind I did it manually.
# Lexical Analyzer Code
```
#include <iostream>
#include <vector>
using namespace std;

    //An enum is a special type that represents a group of constants (unchangeable values)
    enum TokenType
    {
        Number,
        Identifier,
        Equals,
        LParen, RParen,
        BinaryOperator,
        Plus,
        Minus,
        Multiply,
        Divide,

        Be,

    };


/////////////////////////////////Token Class////////////////////////////////////////
    //Can use a struct here as well, just depends on default access modifier
    class Token
    {
    public:
        std::string value;
        TokenType type;
        //Constructor for Token class.
        //Just as a reminder for constructors in C++. 1. Same name as class. 2. No return type. 3. Has to be public.
        Token(std::string Value, TokenType Type)
        {
            //Can also use this.value, this.type, Just personal preference
            value = Value;
            type = Type;
        }
    };
///////////////////////////////////////////////////////////////////////////////

/////////////////////////////////Lexer Class//////////////////////////////////
    class Lexer
    {
    public:
        std::string text;
        int pos = -1;
        char current_char = '\0';//In C++ use '\0' NOT NULL

        //Lexer Constructor
        Lexer(std::string Text)
        {
            text = Text;
            Advance();
        }

        void Advance()
        {
            pos += 1;
            if(pos<text.length())
            {
                current_char=text[pos];
            }
            else
            {
                current_char = '\0';
            }

        }

    std::vector<Token> makeTokens() //Need to use vectors since we cant use dynamic arrays like Token token =[]
        {
        std::vector<Token> tokens;
            while(current_char!='\0')
            {
                if (isdigit(current_char))
                    {
                        tokens.push_back(makeNumber());
                        continue;
                    }

                switch(current_char)
                {
                    case ' ':
                    case '\t' :
                         Advance();
                         break;

                    case '+' :
                        tokens.push_back(Token("+",Plus));
                        Advance();
                        break;
                    case '-' :
                        tokens.push_back(Token("-",Minus));
                        Advance();
                        break;
                    case '*' :
                        tokens.push_back(Token("*",Multiply));
                        Advance();
                        break;
                    case '/' :
                        tokens.push_back(Token("/",Divide));
                        Advance();
                        break;
                    case '(' :
                        tokens.push_back(Token("(",LParen));
                        Advance();
                        break;
                    case ')' :
                        tokens.push_back(Token(")",RParen));
                        Advance();
                        break;
                    default: Advance();
                }

            }

            return tokens;
        }

    Token makeNumber()
    {
        std::string numStr;
        bool hasDot = false;

        while (current_char != '\0' &&
              (isdigit(current_char) || current_char == '.'))
        {
            if (current_char == '.')
            {
                if (hasDot)
                    break; // second dot stop number
                hasDot = true;
            }

            numStr += current_char;
            Advance();
        }

        return Token(numStr, Number);

    }

    };



///////////////////////////////////////////////////////////////////////////////



int main()
{
    Lexer test("12 + 3.14 * (5 - 2)");
    auto tokens = test.makeTokens();

    for (auto& t : tokens)
        cout << t.value << " ";


}
```
# Parser

# AST

# Nodes

# Interpreter

# General Observations

# Notes and Theory

# TO-DO
finish write up, modularization, issues

# Modularization
src/
├── main.cpp

├── lexer/
│   ├── lexer.h
│   ├── lexer.cpp
│   └── token.h

├── parser/
│   ├── parser.h
│   ├── parser.cpp
│   └── ast.h

├── interpreter/
│   ├── interpreter.h
│   └── interpreter.cpp

├── runtime/
│   └── value.h        (future: types, objects, strings)

└── util/
    └── errors.h
# Token.h
```
#pragma once
#include <string>

enum class TokenType {
    Number,
    Identifier,
    Equals,

    Plus, Minus, Multiply, Divide,

    LParen, RParen,
    LBrace, RBrace,

    IF, THEN, ELSE,
    WHILE, DO,

    Less, Greater, LessEq, GreaterEq,
    EqualEqual, NotEqual,

    EOF_TOKEN
};

struct Token {
    TokenType type;
    std::string value;

    Token(TokenType t, std::string v = "")
        : type(t), value(v) {}
};
```
# lexer.h
```
#pragma once
#include <vector>
#include "token.h"

class Lexer {
public:
    Lexer(const std::string& input);
    std::vector<Token> tokenize();

private:
    char current();
    void advance();

    Token makeNumber();
    Token makeIdentifier();

    std::string text;
    size_t pos;
};
```
# AST
```
#pragma once
#include <vector>
#include "token.h"

struct ASTNode {
    virtual ~ASTNode() = default;
};

struct NumberNode : ASTNode {
    double value;
    NumberNode(double v) : value(v) {}
};

struct VarAssignNode : ASTNode {
    std::string name;
    ASTNode* value;
};

struct WhileNode : ASTNode {
    ASTNode* condition;
    ASTNode* body;
};

struct BlockNode : ASTNode {
    std::vector<ASTNode*> statements;
};
```
# Parser.h
```
#pragma once
#include <vector>
#include "ast.h"
#include "token.h"

class Parser {
public:
    Parser(const std::vector<Token>& tokens);
    ASTNode* parse();

private:
    ASTNode* statement();
    ASTNode* expr();
    ASTNode* whileStmt();
    ASTNode* block();

    Token current();
    Token peek();
    void advance();

    std::vector<Token> tokens;
    size_t index;
};
```
# interpreter.h
```
#pragma once
#include <unordered_map>
#include "ast.h"

class Interpreter {
public:
    void execute(ASTNode* node);

private:
    double eval(ASTNode* node);
    std::unordered_map<std::string, double> symbols;
};
```
# main.cpp
```
#include <iostream>
#include "lexer/lexer.h"
#include "parser/parser.h"
#include "interpreter/interpreter.h"

int main() {
    Interpreter interp;

    std::string line;
    while (std::getline(std::cin, line)) {
        try {
            Lexer lex(line);
            Parser parser(lex.tokenize());
            ASTNode* ast = parser.parse();
            interp.execute(ast);
        } catch (const std::exception& e) {
            std::cerr << "Error: " << e.what() << "\n";
        }
    }
}
```


This whole excersise was really good revision for OOP principles, however I completely forgot to modularize my program. Everything was coded in a single main.c file.
