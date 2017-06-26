```javascript
const tokenizer = require('tokenize-monster');

function matchTag(otherwise) {
	return text => tokenizer.matchAndMap(
		text,
		/<[^<>]+>/,
		text => [{
			tag: 'tag',
			text: text
		}],
		otherwise
	);
}

function matchBrace(otherwise) {
	return text => tokenizer.matchAndMap(
		text,
		/{[^{}]+}/,
		text => [{
			tag: 'brace',
			text: text
		}],
		otherwise
	)
}

function matchQuote(otherwise) {
	return text => tokenizer.matchAndMap(
		text,
		/"[^"]+"/,
		text => [{
			tag: 'quote',
			text: text
		}],
		otherwise
	)
}

function ignore(text) {
	return [];
}

const tokens = matchTag(matchBrace(matchQuote(ignore)))("<what> {are} \"you\" <thinking>?")

console.log(tokens)
/* =>
[ { tag: 'tag', text: '<what>' },
  { tag: 'brace', text: '{are}' },
  { tag: 'quote', text: '"you"' },
  { tag: 'tag', text: '<thinking>' } ]
*/
```