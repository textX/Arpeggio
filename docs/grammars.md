# Grammars

With grammar you teach Arpeggio how to parse your inputs.


---

Arpeggio is based
on [PEG grammars](https://en.wikipedia.org/wiki/Parsing_expression_grammar). PEG
is a type of formal grammar that is given as a set of rules for recognizing
strings of the language. In a way it is similar to context-free grammars with a
very important distinction that PEG are always unambiguous. This is achieved by
making choice operator ordered. In PEGs a first choice from left to right that
matches will be used.

!!! note
    More information on PEGs can be found on [this page](http://bford.info/packrat/).

PEG grammar is a set of PEG rules. PEG rules consists of parsing expressions and
can reference (call) each other.

Example grammar in PEG notation:

    first = 'foo' second+ EOF
    second = 'bar' / 'baz'

In this example `first` is the root rule. This rule will match a literal string
`foo` followed by one or more `second` rule (this is a rule reference) followed
by end of input (`EOF`). `second` rule is ordered choice and will match either
`bar` or `baz` in that order.

!!! warning
    Arpeggio requires `EOF` rule/anchor at the end of the root rule if you
    want the whole input to be consumed. If you leave out `EOF` Arpeggio will
    parse as far as it can, leaving the rest of the input unprocessed, and return
    without an error. So, be sure to always end your root rule sequence with
    `EOF` if you want a complete parse.
    

During parsing each successfully matched rule will create a parse tree node. At
the end of parsing a complete [parse tree](parse_trees.md) of the input will be
returned.

In Arpeggio each PEG rule consists of atomic parsing expression which can be:

- **terminal match rules** - create
  a [Terminal nodes](parse_trees.md#terminal-nodes):
    - **String match** - a simple string that is matched literally from the
      input string.
    - **RegEx match** - regular expression match (based on python `re` module).

- **non-terminal match rules** - create
  a [Non-terminal nodes](parse_trees.md#non-terminal-nodes):
    - **Sequence** - succeeds if all parsing expressions matches at current
      location in the defined order. Matched input is consumed.
    - **Ordered choice** - succeeds if any of the given expressions matches at
      the current location. The match is tried in the order defined. Matched
      input is consumed.
    - **Zero or more** - given expression is matched until match is successful.
      Always succeeds. Matched input is consumed.
    - **One or more** - given expressions is matched until match is successful.
      Succeeds if at least one match is done. Matched input is consumed.
    - **Optional** - matches given expression but will not fail if match can't be
      done. Matched input is consumed.
    - **Unordered group** - matches given expressions in any order. Each given
      expression must be matched exactly once. Expressions are repeatedly tried
      from left to right until any succeeds, the process is repeated ignoring
      already matched expressions, thus the behavior is deterministic. Matched
      input is consumed.
    - **And predicate** - succeeds if given expression matches at current
      location but does not consume any input.
    - **Not predicate** - succeeds if given expression **does not** match at
      current location but does not consume any input.

PEG grammars in Arpeggio may be written twofold:

- Using Python statements and expressions.
- Using textual PEG syntax (currently there are two variants, see below).


## Grammars written in Python

Canonical form of grammar specification uses Python statements and expressions.

Here is an example of arpeggio grammar for simple calculator:

    def number():     return _(r'\d*\.\d*|\d+')
    def factor():     return Optional(["+","-"]), [number,
                              ("(", expression, ")")]
    def term():       return factor, ZeroOrMore(["*","/"], factor)
    def expression(): return term, ZeroOrMore(["+", "-"], term)
    def calc():       return OneOrMore(expression), EOF

Each rule is given in the form of Python function. Python function returns data
structure that maps to PEG expressions.

- **Sequence** is represented as Python tuple.
- **Ordered choice** is represented as Python list where each element is one
  alternative.
- **One or more** is represented as an instance of `OneOrMore` class.
  The parameters are treated as a containing sequence.
- **Zero or more** is represented as an instance of `ZeroOrMore` class.
  The parameters are treated as a containing sequence.
- **Optional** is represented as an instance of `Optional` class.
- **Unordered group** is represented as an instance of `UnorderedGroup` class.
- **And predicate** is represented as an instance of `And` class.
- **Not predicate** is represented as an instance of `Not` class.
- **Literal string match** is represented as string or regular expression given
  as an instance of `RegExMatch` class.
- **End of string/file** is recognized by the `EOF` special rule.

For example, the `calc` language consists of one or more `expression` and
end of file.

`factor` rule consists of optional `+` or `-` char matched in that order
(they are given in Python list thus ordered choice) followed by the ordered
choice of `number` rule and a sequence of `expression` rule in brackets.
This rule will match an optional sign (`+` or `-` tried in that order) after
which follows a `number` or an `expression` in brackets (tried in that
order).

From this description Arpeggio builds **the parser model**. Parser model is a
graph of parser expressions (see [Grammar
visualization](debugging.md#visualization)).  Each node of the graph is
an instance of some of the classes described above which inherits
`ParserExpression`.

Parser model construction is done during parser instantiation. For example, to
instantiate `calc` parser you do the following:

```python
parser = ParserPython(calc)
```

Where `calc` is the function defining the root rule of your grammar. There is no
code generation. Parser works as an interpreter for your grammar. The grammar is
used to configure Arpeggio parser to recognize your language (in this case the
`calc` language). In other words, Arpeggio interprets the parser model (your
grammar).

After parser construction your can call `parser.parse` to parse your input text.

```python
input_expr = "-(4-1)*5+(2+4.67)+5.89/(.2+7)"
parse_tree = parser.parse(input_expr)
```

Arpeggio will start from the root node and traverse _the parser model graph_
consuming all matched input. When all root node branches are traversed the
parsing is done and _the parse tree_ is returned.

You can navigate and analyze parse tree or transform it using visitor pattern to
some more usable form (see [Semantic analysis - Visitors](semantics.md#visitors))


### Regex matches

A regex match is created with `RegExMatch` (usually imported as `_`). Its
optional arguments control how the pattern is compiled and how the match is
shown in error messages and parse trees:

- `ignore_case` (`True` or `False`) - match the pattern case-insensitively or
  case-sensitively. When it is not given, the `ignore_case` setting of the
  parser is used (see [Parser configuration](configuration.md)).
- `multiline` (`True` or `False`) - allow `.` to match newline characters.
  `True` adds the `re.DOTALL` flag and `False` removes it. When it is not
  given, `re_flags` is used unchanged.
- `re_flags` - flags passed to Python's `re.compile`. The default is
  `re.MULTILINE`. `ignore_case` and `multiline` add or remove their flag on top
  of these flags.
- `str_repr` - text used to represent the match in error messages and in the
  parse tree. The default is the pattern itself.

For example, a C-style comment can span multiple lines when `multiline=True` is
set:

```python
from arpeggio import ParserPython, RegExMatch


def comment():
    return RegExMatch(r"/\*.*\*/", multiline=True)


parser = ParserPython(comment, skipws=False)
parser.parse("/* first line\nsecond line */")
```

The same result is obtained by passing the `re.DOTALL` flag explicitly:

```python
import re


def comment():
    return RegExMatch(r"/\*.*\*/", re_flags=re.DOTALL)
```

`ignore_case=True` forces case-insensitive matching even when the parser is
case-sensitive. A custom `str_repr` can give a shorter name for the match:

```python
def keyword():
    return RegExMatch(r"yes", ignore_case=True, str_repr="YES")
```


### Overriding of special rule classes

As we noted above some parsing rules are mapped to Python types (`Sequence` to
a tuple, `OrderedChoice` to a list and `StrMatch` to a string). Sometimes it is
useful to override classes that will be instantiated by Arpeggio to provide
altered behavior.

For example, if we want to [suppress all string
matches](parse_trees.md#suppressing-parse-tree-nodes) we can register our version
of `StrMatch` which sets `suppress` to `True`:

```python
class SuppressStrMatch(StrMatch):
    suppress = True


def grammar():
    return "one", "two", RegExMatch(r"\d+"), "three"


parser = ParserPython(grammar, syntax_classes={"StrMatch": SuppressStrMatch})

result = parser.parse("one two 42 three")

# Only regex will end up in the tree
assert len(result) == 1
assert result[0] == "42"
```

We use `syntax_classes` parameter to `ParserPython` of `dict` type where keys
are names of the original classes and values are our modified class. Now,
Arpeggio will instantiate our class whenever it encounters Python string in the
grammar.

This feature is, obviously, only available for grammars written in Python.


## Grammars written in PEG notations

Grammars can also be specified using PEG notation. There are actually two of
them at the moment and both notations are implemented using canonical Python
based grammars (see
modules
[arpeggio.peg](https://github.com/textX/Arpeggio/blob/master/arpeggio/peg.py) and
[arpeggio.cleanpeg](https://github.com/textX/Arpeggio/blob/master/arpeggio/cleanpeg.py)).

There are no significant differences between those two syntax. The first one use
more traditional approach using `<-` for rule assignment and `;` for the rule
terminator. The second syntax (from `arpeggio.cleanpeg`) uses `=` for assignment
and does not use rule terminator. Which one you choose is totally up to you. If
your don't like any of these syntaxes you can make your own (look at
`arpeggio.peg` and `arpeggio.cleanpeg` modules as an example).

An example of the `calc` grammar given in PEG syntax (`arpeggio.cleanpeg`):

```python
number = r'\d*\.\d*|\d+'
factor = ("+" / "-")? (number / "(" expression ")")
term = factor (( "*" / "/") factor)*
expression = term (("+" / "-") term)*
calc = expression+ EOF
```

Each grammar rule is given as an assignment where the LHS is the rule name (e.g.
`number`) and the RHS is a PEG expression.

- **Literal string matches** are given as strings (e.g. `"+"`).
- **Regex matches** are given as strings with prefix `r` (e.g.
  `r'\d*\.\d*|\d+'`).
- **Sequence** is a space separated list of expressions (e.g. `expression+
  EOF` is a sequence of two expressions).
- **Ordered choice** is a list of expression separated with `/` (e.g. `"+" /
  "-"`).
- **Optional** expression is specified by `?`operator (e.g. `expression?`) and
  matches zero or one occurrence of *expression*
- **Zero or more** expression is specified by `*` operator (e.g. `(( "*" /
  "/" ) factor)*`).
- **One of more** is specified by `+` operator (e.g. `expression+`).
- **Unordered group** is specified by `#` operator (e.g. `sequence#`). It has
  sense only if applied to the sequence expression. Elements of the sequence are
  matched in any order.
- **And predicate** is specified by `&` operator (e.g. `&expression` - not
  used in the grammar above).
- **Not predicate** is specified by `!` operator (e.g. `!expression` - not
  used in the grammar above).
- A special rule `EOF` will match end of input string.

In the RHS a rule reference is a name of another rule. Parser will try to match
another rule at that location.

Literal string matches and regex matches follow the same rules as Python itself
would use for
single-quoted
[string literals](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals),
regarding the escaping of embedded quotes, and the translation of escape
sequences. Literal string matches are treated as normal (non-raw) string
literals, and regex matches are treated as raw string literals. Triple-quoting,
and the 'r', 'u' and 'b' prefixes, are not supported – note than in arpeggio PEG
grammars, all strings are Unicode, and the 'r' prefix denotes a regular
expression.

Creating a parser using PEG syntax is done by the class `ParserPEG` from the
`arpeggio.peg` or `arpeggio.cleanpeg` modules.

```python
from arpeggio.cleanpeg import ParserPEG

parser = ParserPEG(calc_grammar, "calc")
```

Where `calc_grammar` is a string with the grammar given above and the `"calc"`
is the name of the root rule of the grammar.

After this you get the same parser as with the `ParserPython`. There is no
difference at all so you can parse the same language.

```python
input_expr = "-(4-1)*5+(2+4.67)+5.89/(.2+7)"
parse_tree = parser.parse(input_expr)
```

!!! note
    Just remember that using textual PEG syntax imposes a slight overhead since
    the grammar must be parsed and the parser for your language must be built by
    semantic analysis of grammar parse tree.  If you plan to instantiate your
    parser once and than use it many times this shall not have that much of
    performance hit but if your workflow introduce instantiating parser each time
    your parse some input than consider defining your grammar using Python as it
    will start faster.  Nevertheless, the parsing performance will be the same in
    both approach since the same code for parsing is used.


## Grammar validation

Some grammars, although syntactically well-formed, are pathological and can
never parse any input. The most dangerous case is a **non-consuming match
inside a repetition** (`ZeroOrMore`, `OneOrMore`).

Consider:

    rule = ('a'?)* EOF

The body of `ZeroOrMore` is `'a'?` (Optional). On input where `'a'` does not
match, `'a'?` succeeds by matching the empty string. `ZeroOrMore` then tries
again from the same input position, succeeds again, and loops forever. Such a
grammar would hang the parser.

Arpeggio detects these invalid grammars at **parser construction time** and
raises a `GrammarError`, before any input is parsed:

```python
from arpeggio import ParserPython, ZeroOrMore, Optional, EOF, GrammarError


def bad_grammar():
    return ZeroOrMore(Optional("x")), EOF


try:
    ParserPython(bad_grammar)
except GrammarError as e:
    print(e)  # Non-consuming match inside ZeroOrMore. ...
```

The validation runs automatically when a parser is constructed, for all three
grammar definition approaches (Python grammars, `arpeggio.peg` and
`arpeggio.cleanpeg` notations), and also for the comments model if defined.

The offending parser model node is available on the exception as
`GrammarError.expression`:

```python
except GrammarError as e:
    offending_repetition = e.expression  # ZeroOrMore/OneOrMore node
```

### What is considered non-consuming

An expression is considered non-consuming (nullable) if it can succeed without
consuming any input:

- `Optional`, `ZeroOrMore` and the syntax predicates `And`/`Not`
- `RegExMatch` whose regex can match the empty string (e.g. `r'.*'`)
- `StrMatch` matching the empty string
- `Sequence` where all elements are non-consuming
- `OrderedChoice` where at least one alternative is non-consuming

A repetition whose body is (or may lead to) a non-consuming match is rejected.
Note that a *left-recursive* rule inside a repetition is deliberately **not**
rejected: such cycles cause a `RecursionError` at parse time rather than an
infinite repetition loop (see [Troubleshooting](troubleshooting.md#left-recursion-and-recursionerror)).

### Fixing non-consuming repetitions

Make sure the repetition body always consumes input when it succeeds, e.g. by
adding a mandatory consuming element:

```python
# broken - hangs the parser
def bad():
    return ZeroOrMore(Optional("x")), EOF


# fixed - always consumes at least one character when it matches
def good():
    return ZeroOrMore(("x", Optional("y"))), EOF
```

### Attaching metadata to parser model nodes

Each parser expression (`ParsingExpression`) has an opaque `user_data`
dictionary that Arpeggio never touches or interprets. You can use it to attach
arbitrary metadata to parser model nodes, e.g. the source position in a
grammar description, and read it back from `GrammarError.expression.user_data`
when validation fails:

```python
repetition = ZeroOrMore(Optional("x"), user_data={"source_pos": 42})


def grammar():
    return repetition, EOF


try:
    ParserPython(grammar)
except GrammarError as e:
    print(e.expression.user_data["source_pos"])  # 42
```

### Validating an existing parser model

Parser models built by hand (not through a `Parser` constructor) can be
validated explicitly with the public function `validate_parser_model`:

```python
from arpeggio import validate_parser_model

validate_parser_model(my_parser_model)
```
