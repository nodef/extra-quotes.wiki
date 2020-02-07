Loads quotes from Wikiquote, or local (movies).

```javascript
const quotes = require('extra-quotes');

await quotes.load('mahatma gandhi');
/* loads Mahatma Gandhi quotes from Wikiquote */

await quotes.load('arnold', {all: false});
/* loads only Arnold Schwarzenegger quotes from Wikiquote*/

await quotes.load();
/* loads local popular movie quotes */

quotes.corpora;
// Map {'Mahatma Gandhi' => quotes, 'Arnold Schwarzenegger' => quotes, '' => movie quotes}

quotes('success');
// [ { text:
//      "Satan's successes are the greatest when he appears with the name of God on his lips.",
//     by: 'Mahatma Gandhi',
//     ref:
//      `"The Inwardness of Non-Co-operation". Quoted in Freedom's Battle: Being a Comprehensive Collection of Writings and Speeches (1922), p. 144.` },
//   { text:
//      "Just remember, you can't climb the ladder of success with your hands in your pockets.",
//     by: 'Arnold Schwarzenegger',
//     ref:
//      'Commencement Speech at University of Southern California (May 2009).' } ]

// NOTE: by default, quote texts longer that 160 characters are ignored.
//       to include them, try: quotes('success', null, {filter: null});
```
<br>
<br>

## reference

```javascript
BiMap.prototype.set(key, value);
// key:   key of the element to add
// value: value of the element to add
// return -> map (this)
```
<br>
<br>

## references

- [BiMap by Guillaume Plique](https://yomguithereal.github.io/mnemonist/bi-map)
- [bimap by James Daab](https://www.npmjs.com/package/bimap)
- [Bidirectional Map by Joni Salonen, mawia
](https://stackoverflow.com/a/9783084/1413259)
- [Bi-directional Map in Java? by Willie Scholtz, Danijel](https://stackoverflow.com/a/10699528/1413259)
- [Chapter 13. Boost.Bimap by Boris Schäling](https://theboostcpplibraries.com/boost.bimap)
- [Chapter 1. Boost.Bimap by Matias Capeletto](https://www.boost.org/doc/libs/1_68_0/libs/bimap/doc/html/index.html)
- [Guava's Bidirectional Maps by Dustin Marx](https://dzone.com/articles/guavas-bidirectional-maps)
- [Interface BiMap<K,V>](https://guava.dev/releases/19.0/api/docs/com/google/common/collect/BiMap.html)
- [Bidirectional map](https://en.wikipedia.org/wiki/Bidirectional_map)
- [Map by MDN contributors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
