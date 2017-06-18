API Reference
=============

### tokenize

#### Syntax

```javascript
function tokenize(str: string): TokenList
function tokenize(arr: string[]): TokenList
```

### toTokenList

#### Syntax

```typescript
function toTokenList(arr: Term[]): TokenList
```

### Term

#### Syntax

```typescript
class Term {
  public tag: string;
  public text: string;
  public tokenized: boolean;
  public data: any;

  constructor(term: Term)
}
```

### TokenList

#### Syntax

```typescript
class TokenList {
  public terms: Token[]

  constructor(terms: Token[])
}
```

### TokenList.prototype.tag

#### Syntax

```typescript
class TokenList {
  tag(
    tagName: string,
    regexp: RegExp,
    mapper: (text: string, start: number, end: number, str: string) => any,
    otherwise: (text: string, start: number, end: number, str: string) => any
  ): TokenList
}
```

### TokenList.prototype.split

#### Syntax

```typescript
class TokenList {
  split(
    tagName: string,
    regexp: RegExp,
    mapper: (text: string, start: number, end: number, str: string) => any,
    otherwise: (text: string, start: number, end: number, str: string) => any
  ): TokenList
}
```
