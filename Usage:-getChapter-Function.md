# getChapter Function

The `getChapter` function is another core component of the Best Bible package, allowing you to retrieve specific chapters from the Bible with various output options.

## Function Signature

```javascript
function getChapter(bookName, chapterNumber, outputType = "default", cleanVerse = true)
```

## Parameters

1. `bookName` (string): The name of the book containing the chapter.
2. `chapterNumber` (number): The number of the chapter.
4. `outputType` (string, optional): The type of output format desired. Default is "default".
   - Possible values: "default", "indexed", "string"
5. `cleanVerse` (boolean, optional): Whether to clean the verses in each chapter before returning them. Default is true.

## Return Value

The function returns either an array or a string, depending on the `outputType` parameter:

- For "default": Returns an array with a single element containing the chapter content.
- For "indexed": Returns an array with a single object containing detailed chapter information.
- For "string": Returns a formatted string with the chapter's verse references and content.

## Usage Examples

### Basic Usage

```javascript
const { getChapter } = require('best-bible');

const chapter = getChapter('John', 3);
console.log(chapter);
```

### Using Different Output Types

1. Default Output:
```javascript
const chapter = getChapter('Psalms', 23);
console.log(chapter);
// Output: ['Verse', 'Verse', 'Verse']
```

2. Indexed Output:
```javascript
const chapter = getChapter('Genesis', 1, 'indexed');
console.log(chapter);
// Output: [
// {
//   key: 'Genesis 1:1',
//   book: 'Genesis',
//   chapter: '1',
//   verse: '1',
//   content: 'In the beginning, God created the heavens and the earth.'
// }
// etc.
]
```

3. String Output:
```javascript
const chapter = getChapter('Proverbs', 3, 'string');
console.log(chapter);
// Output: 'Proverbs 3:1 - ... Proverbs 3:2 - ... etc.'
```

### Using the cleanVerse Option

```javascript
const chapter = getChapter('John', 3, 25, 'default', false);
console.log(chapter);
// Output: ['..', '# Then there arose a question between [some] of John's disciples and the Jews about purifying.', '...']

const cleanedChapter = getChapter('John', 3, 25, 'default', true);
console.log(cleanedChapter);
// Output: ['...', 'Then there arose a question between some of John's disciples and the Jews about purifying.', '...']
```

## Error Handling

The function will throw an Error if an invalid chapter reference is provided:

```javascript
try {
    const chapter = getChapter('Genesis', 100,);
} catch (error) {
    console.error(error.message); // Output: 'Invalid chapter reference'
}
```

## Best Practices

1. Always use valid book names and chapter numbers to avoid errors.
2. Choose the appropriate `outputType` based on your application's needs.
3. Use the `cleanVerse` option when you need to remove any formatting or special characters from the verse content.

## Related Functions

- [`getVerse`](https://github.com/The-Best-Codes/best-bible/wiki/Usage:-getVerse-Function): Retrieves an entire chapter of a book.
- `getBook`: Retrieves an entire book of the Bible.

For more detailed information on these and other functions, please refer to the other Wiki Pages.