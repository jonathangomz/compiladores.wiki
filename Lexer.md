## Class Lexer

The class lexer simulate the function of a lexical analyzer that divide the input on valid tokens. Or better yet, "In computer science, lexical analysis, lexing or tokenization is the process of converting a sequence of characters (such as in a computer program or web page) into a sequence of tokens" - Wikipedia.

### Methods
`NextToken()`  => returns `Token`

**Description:**

This method detect the next token avaliable in the input and will return it. Will do this until all posible tokens was returned.  At last, it will return a token of type _EOL_ after return all the tokens. The input text is asigned from the beginning when the class is inizialited.

`ListofTokens()` => 'ArrayList<Token>'

**Description:**

This method is used to obtain a list of all tokens in a text. Use the method NextToken in a loop adding each token to the list in each iteration.