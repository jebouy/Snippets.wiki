  // Allow only alphabets and numbers, tab and space

  onChange = (event, data) => {
        if (/[^a-zA-Z0-9,\t\s']/.test(data.value)) {
            event.preventDefault();
            return;
        }       
    };