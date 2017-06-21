# Dive In

The core consists of following three features:
- `map`
- `replace`
- `group`

The tokenization is divided into three steps. Fist the tokenizer process a string into terms and tokens using `map` function:

```javascript
let terms = map(
  "i'd <like> to <drink> some <milk>",
  /<[^<>]+>/,
  (text, start, end) => {
    return {
      tag: 'tag',
      text: text,
      fromCol: start,
      toCol: end,
      tokenized: true
    }
  },
  (text, start, end) => {
    return {
      text: text,
      fromCol: start,
      toCol: end,
      tokenized: false
    }
  }
)
```

Now, the output list contains either terms (untokenized parts of the string) and tokens:

```javascript
[ { text: 'i\'d ', fromCol: 0, toCol: 4, tokenized: false }, // <- term
  { tag: 'tag',
    text: '<like>',
    fromCol: 4,
    toCol: 10,
    tokenized: true }, // <- token
  { text: ' to ', fromCol: 10, toCol: 14, tokenized: false },
  { tag: 'tag',
    text: '<drink>',
    fromCol: 14,
    toCol: 21,
    tokenized: true },
  { text: ' some ', fromCol: 21, toCol: 27, tokenized: false },
  { tag: 'tag',
    text: '<milk>',
    fromCol: 27,
    toCol: 33,
    tokenized: true },
  { text: '', fromCol: 33, toCol: 33, tokenized: false } ]
```

Here is the second part of the tokenization, we split a term into tokens:

```javascript
function termToTokens(term) {
  return map(
    term.text,
    /\s+/,
    (text, start, end) => null,
    (text, start, end) => {
      return {
        tag: "word",
        text: text,
        startCol: term.fromCol + start,
        endCol: term.fromCol + end,
        tokenized: true
      }
    }
  ).filter(token => !!token)
}
```

Then, we'll replace it with these tokens inside the list:

```javascript
let tokens = replace(
  terms,
  term => !term.tokenized,
  termToTokens
)
```

Now we've already have a list of tokens:

```javascript
[ { tag: 'word',
    text: 'i\'d',
    startCol: 0,
    endCol: 3,
    tokenized: true },
  { tag: 'word', text: '', startCol: 4, endCol: 4, tokenized: true },
  { tag: 'tag',
    text: '<like>',
    fromCol: 4,
    toCol: 10,
    tokenized: true },
  { tag: 'word',
    text: '',
    startCol: 10,
    endCol: 10,
    tokenized: true },
  { tag: 'word',
    text: 'to',
    startCol: 11,
    endCol: 13,
    tokenized: true },
  { tag: 'word',
    text: '',
    startCol: 14,
    endCol: 14,
    tokenized: true },
  { tag: 'tag',
    text: '<drink>',
    fromCol: 14,
    toCol: 21,
    tokenized: true },
  { tag: 'word',
    text: '',
    startCol: 21,
    endCol: 21,
    tokenized: true },
  { tag: 'word',
    text: 'some',
    startCol: 22,
    endCol: 26,
    tokenized: true },
  { tag: 'word',
    text: '',
    startCol: 27,
    endCol: 27,
    tokenized: true },
  { tag: 'tag',
    text: '<milk>',
    fromCol: 27,
    toCol: 33,
    tokenized: true },
  { tag: 'word',
    text: '',
    startCol: 33,
    endCol: 33,
    tokenized: true } ]
```

The final step is to group tokens into groups. Consider the following example:

```javascript
let tokens = ["<", "what", ">", "is", "<", "this", ">", "thing", "?"]
```

We need to group tag inner contents into tag groups and tag outter contents into common groups. To do that we'll use `group` function:

```javascript
group(
  ["<", "what", ">", "is", "<", "this", ">", "thing", "?"],
  (prev, cur) => cur === "<",
  (prev, cur) => prev === ">",
  (start, end, arr) => [{
    tag: 'tag',
    tokens: arr.slice(start + 1, end - 1)
  }],
  (start, end, arr) => [{
    tag: 'common',
    tokens: arr.slice(start, end)
  }]
)
```

Output:

```javascript
[ { tag: 'common', tokens: [] },
  { tag: 'tag', tokens: [ 'what' ] },
  { tag: 'common', tokens: [ 'is' ] },
  { tag: 'tag', tokens: [ 'this' ] },
  { tag: 'common', tokens: [ 'thing', '?' ] } ]
```

