
<h1> Filter Array </h1>
const filterArray = (arr: IWine[], valueToFilter: string) =>
        arr.filter((item) =>
            Object.values(item).some((val) => String(val).toLowerCase().includes(valueToFilter.toLowerCase()))
        );

<h1> Highlight a word in a text data <h1>

 const textData = 'data to search';

// highlight text based on the index and find text

    const highlightMatch = (index: number, textToMatch: string): string => {
        const findResults = textToMatch
            ? textData.split(new RegExp(`(${textToMatch})`, 'gi')).map((word, i) => ({
                text: word,
                highlight: i % 2 === 1,
            }))
            : [{ text: textData }];

        const highlightIndexInRange = index >= 0 && index < findResults.length;
        let highlightIndexIncreament = -1;
        return findResults
            .map((result, i) => {
                const castedResult = result as { text: string; highlight: boolean };

                if (castedResult.highlight === true)
                    highlightIndexIncreament = highlightIndexIncreament === -1 ? 0 : (highlightIndexIncreament += 1);

                const isHighlightedOrange =
                    highlightIndexInRange && highlightIndexIncreament === index && castedResult.highlight === true;

                const isHighlighted =
                    highlightIndexInRange && castedResult.highlight === true && isHighlightedOrange === false;

                return `<span style="background-color:  ${
                    // eslint-disable-next-line no-nested-ternary
                    isHighlightedOrange ? 'orange' : isHighlighted ? 'yellow' : 'transparent'
                    }">${result.text}</span>`;
            })
            .join('');
    };