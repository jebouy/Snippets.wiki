<h1>Allow only alphabets and numbers, tab and space</h1>

  onChange = (event, data) => {
        if (/[^a-zA-Z0-9,\t\s']/.test(data.value)) {
            event.preventDefault();
            return;
        }       
    };

<h1> Regular expression pattern for valid height values </h1>
    const validHeightOrWidthRegex = /^(\d+|auto)(px|rem|em)?$/;

    // Check if the height value matches the regular expression pattern
    const isValidHeight = validHeightOrWidthRegex.test(height ?? 'auto');
    // Set validated height to 'auto' if it is not valid
    const processedHeight = isValidHeight ? height ?? 'auto' : 'auto';


<h1> OR match eg: "value1" OR "value2" </h1>
const orMatch = valueToMatch.match(/^(".*") OR (".*")$/);

<h1> : match eg attributeName:"search text" </h1>
const regexSearchAttributeMatch = props.text.match(/[^:"\s]+:[ ]*"[^"]+"/);

<h1> Exact match eg "value to filter" </h1>
const regexMatch = valueToMatch.match(/^"[^"]*"$/);

<h1> Get count of a text occurance from a string </h1>
    const totalCountOfFindTextOccurance = (textToMatch: string | undefined): number => {
        if (textToMatch === undefined || textToMatch === '') return 0;

        const regex = new RegExp(textToMatch, 'gi');
        const matches = textData.match(regex);
        return matches ? matches.length : 0;
    };