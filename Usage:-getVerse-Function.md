Here's a comprehensive page for the `getVerse` function usage:

# getVerse Function

The `getVerse` function is a core component of the Best Bible package, allowing you to retrieve specific verses from the Bible with various output options.

## Function Signature

```javascript
function getVerse(bookName, chapterNumber, verseNumber, outputType = "default", cleanVerse = true)
```

## Parameters

1. `bookName` (string): The name of the book containing the verse.
2. `chapterNumber` (number): The number of the chapter containing the verse.
3. `verseNumber` (number): The number of the verse to retrieve.
4. `outputType` (string, optional): The type of output format desired. Default is "default".
   - Possible values: "default", "indexed", "string"
5. `cleanVerse` (boolean, optional): Whether to clean the verse before returning it. Default is true.

## Return Value

The function returns either an array or a string, depending on the `outputType` parameter:

- For "default": Returns an array with a single element containing the verse content.
- For "indexed": Returns an array with a single object containing detailed verse information.
- For "string": Returns a formatted string with the verse reference and content.

## Usage Examples

### Basic Usage

```javascript
const { getVerse } = require('best-bible');

const verse = getVerse('John', 3, 16);
console.log(verse);
// Output: ['For God so loved the world, that he gave his only Son, that whoever believes in him should not perish but have eternal life.']
```

### Using Different Output Types

1. Default Output:
```javascript
const verse = getVerse('Psalms', 23, 1);
console.log(verse);
// Output: ['The LORD is my shepherd; I shall not want.']
```

2. Indexed Output:
```javascript
const verse = getVerse('Genesis', 1, 1, 'indexed');
console.log(verse);
// Output: [{
//   key: 'Genesis 1:1',
//   book: 'Genesis',
//   chapter: '1',
//   verse: '1',
//   content: 'In the beginning, God created the heavens and the earth.'
// }]
```

3. String Output:
```javascript
const verse = getVerse('Proverbs', 3, 5, 'string');
console.log(verse);
// Output: 'Proverbs 3:5 - Trust in the LORD with all your heart, and do not lean on your own understanding.'
```

### Using the cleanVerse Option

```javascript
const verse = getVerse('John', 3, 25, 'default', false);
console.log(verse);
// Output: ['# Then there arose a question between [some] of John's disciples and the Jews about purifying.']

const cleanedVerse = getVerse('John', 3, 25, 'default', true);
console.log(cleanedVerse);
// Output: ['Then there arose a question between some of John's disciples and the Jews about purifying.']
```

## Error Handling

The function will throw an Error if an invalid verse reference is provided:

```javascript
try {
    const verse = getVerse('InvalidBook', 1, 1);
} catch (error) {
    console.error(error.message); // Output: 'Invalid verse reference'
}
```

## Best Practices

1. Always use valid book names, chapter numbers, and verse numbers to avoid errors.
2. Choose the appropriate `outputType` based on your application's needs.
3. Use the `cleanVerse` option when you need to remove any formatting or special characters from the verse content.

## Related Functions

- `getChapter`: Retrieves an entire chapter of a book.
- `getBook`: Retrieves an entire book of the Bible.

For more detailed information on these and other functions, please refer to the other Wiki Pages.