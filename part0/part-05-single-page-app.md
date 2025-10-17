flowchart TD
    A[browser] -->|GET https://studies.cs.helsinki.fi/exampleapp/spa| B[Server]
    B --> C[HTML document]
    C -->|GET https://studies.cs.helsinki.fi/exampleapp/main.css| D[Server]
    D --> E[css file]
    E -->|GET https://studies.cs.helsinki.fi/exampleapp/spa.js| F[Server]
    F --> G[JavaScript file] 
    %%The browser starts executing the JS code that fetches the JSON from the server
    G --> |GET https://studies.cs.helsinki.fi/exampleapp/data.json| H[Server]
    H --> I[" JSON data: [{'content': 'reload', 'date': '2025-10-16'}, ...]"] 
    %% the brower executes the callback funcion that renders the notes