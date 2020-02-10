Lists matching quotes.

```javascript
quotes(text, from, options);
// text: text to match in quotes
// from: display quotes from corpus (null => all)
// options: {filter, random, limit}

// from: display quotes from corpus (null => all)
from = 'corpus1,corpus2,...';
from = ['corpus1', 'corpus2', ...];
from = /^corpus1$|^corpus2$|.../;
from = c => ['corpus1', 'corpus2', ...].includes(c);

// options: {filter, random, limit}
filter = q => q.text.length <= 160; // filter quotes by
random = false; // randomly shuffle quotes
limit  = -1;    // limit number of quotes (-1 => all)
```
