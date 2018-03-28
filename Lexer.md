The class lexer simulate the function of a lexical analyzer that divide the input on valid tokens. Or better yet, "In computer science, lexical analysis, lexing or tokenization is the process of converting a sequence of characters (such as in a computer program or web page) into a sequence of tokens" - Wikipedia.

### Methods

***

`NextToken()`  => returns `Token`

**Description:**

This method detect the next token avaliable in the input and will return it. Will do this until all posible tokens was returned.  At last, it will return a token of type _EOL_ after return all the tokens. The input text is asigned from the beginning when the class is inizialited.

Example:

```
Lexer lex = Compiler("a+b");
Token a = lex.NextToken();
Token b = lex.NextToken();
Console.WriteLine(string.Format("{0}: {1}", a.Text, a.Type)); //It will display => a: ID
Console.WriteLine(string.Format("{0}: {1}", b.Text, b.Type)); //It will display => +: SUM
```

***

`ListofTokens()` => 'ArrayList<Token>'

**Description:**

This method is used to obtain a list of all tokens in a text. Use the method NextToken in a loop adding each token to the list in each iteration.

Example:
```
Lexer lex = Compiler("a+b");
ArrayList<Token> listTokens = lex.ListOfTokens();
listTokens.ForEach(delegate(Token, t){
  Console.WriteLine(string.Format("{0}: {1}", t.Text, t.Type)); 
});
//It will display:
// a: ID
// +:SUM
// b: ID
```
_Possible issues using NextToken after use the method ListOfTokens. May be it will consume all the tokens and then NextToken will return EOL consecutive_
***