<h1>Allow only alphabets and numbers, tab and space</h1>

  onChange = (event, data) => {
        if (/[^a-zA-Z0-9,\t\s']/.test(data.value)) {
            event.preventDefault();
            return;
        }       
    };

<h1> Regular expression pattern for valid height values</h1>
    const validHeightOrWidthRegex = /^(\d+|auto)(px|rem|em)?$/;

    // Check if the height value matches the regular expression pattern
    const isValidHeight = validHeightOrWidthRegex.test(height ?? 'auto');
    // Set validated height to 'auto' if it is not valid
    const processedHeight = isValidHeight ? height ?? 'auto' : 'auto';