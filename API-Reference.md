API Reference
=============

Table of contents
-----------------

> Common:
>
> - [tag](#tag)
> - [toTokenList](#totokenlist)
> - [Term](#term)
> - [TokenList](#tokenlist)
>
> Advance:
>
> - [map](#map)
> - [replace](#replace)
> - [mapAndFlatten](#mapandflatten)
> - [group](#group)
> - [groupable](#groupable)
> - [deepGroup](#deepgroup)
> - [unmatch](#unmatch)

Common
------



Advance
-------

### tag

#### Syntax

```typescript
function tag(str: string): TokenList;
function tag(arr: string[]): TokenList;
```

### toTokenList

#### Syntax

```typescript
function toTokenList(tokens: Term[]): TokenList;
```

### map

#### Syntax

```typescript
function map(
  str: string,
  regexp: RegExp,
  mapper: (text, start, end, _str) => any,
  otherwise: (text, start, end, _str) => any,
  flag: boolean
): any[]
```

#### Example

```typescript
map('give <me> some <tags>', /<[^><]>/,
  (text, start, end) => ['tag', text, start, end],
  (text, start, end) => ['text', text, start, end])

/*
Output:

[ [ 'text', 'give ', 0, 5 ],
  [ 'tag', '<me>', 5, 9 ],
  [ 'text', ' some ', 9, 15 ],
  [ 'tag', '<tags>', 15, 21 ],
  [ 'text', '', 21, 21 ] ]
*/
```

### replace

#### Syntax

```typescript
function replace(
  arr: any[],
  matcher: (cur, index, _arr) => boolean,
  replacer: (cur, index, _arr) => any[]
): any[]
```

#### Example

```typescript
replace(
  [1, 2, 3, 4, 5],
  item => item % 2 === 0,
  item => ['is', 'even']
)

// Output: [ 1, 'is', 'even', 3, 'is', 'even', 5 ]
```

### mapAndFlatten

#### Syntax

```typescript
function mapAndFlatten(
  arr: any[],
  mapper: (cur, index, _arr) => any[]
): any[]
```

#### Example

```typescript
mapAndFlatten(
  [1, 2, 3, 4, 5],
  item => item % 2 === 0
    ? ['is', 'even']
    : ['is', 'odd']
)

// Output: [ 'is', 'odd', 'is', 'even', 'is', 'odd', 'is', 'even', 'is', 'odd' ]
```

### group

#### Syntax

```typescript
function group(
  arr: any[],
  startMatcher: (prev, cur, index, _arr) => boolean,
  endMatcher: (prev, cur, index, _arr) => boolean,
  grouper: (startIndex, endIndex, _arr) => any[],
  others: (startIndex, endIndex, _arr) => any[]
): any[]
```

#### Example

```typescript
group(
  ["<", "what", ">", "is", "<", "this", ">", "thing", "?"],
  (prev, cur) => cur === "<",
  (prev, cur) => prev === ">",
  (start, end, arr) => [arr.slice(start, end)],
  (start, end, arr) => arr.slice(start, end)
)

// Output: [ [ '<', 'what', '>' ], 'is', [ '<', 'this', '>' ], 'thing', '?' ]
```
   

