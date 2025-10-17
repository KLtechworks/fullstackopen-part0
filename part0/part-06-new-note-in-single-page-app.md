flowchart TD
    A[user create a new note into the text field] -->| when user clicks 'save' button| C[browser will send the user input to the server ] 
    C -->|POST to server /notes https://studies.cs.helsinki.fi/exampleapp/new_note_spa| D[Server] 
    D --> E[browser]
    E[browser] -->|GET https://studies.cs.helsinki.fi/exampleapp/spa| F[Server]
    F --> G[HTML document]
    G -->|GET https://studies.cs.helsinki.fi/exampleapp/main.css| I[Server]
    I --> J[css file]
    J -->|GET https://studies.cs.helsinki.fi/exampleapp/spa.js| K[Server]
    K --> L[JavaScript file] 
    %%The browser starts executing the JS code that fetches the JSON from the server
    L --> |GET https://studies.cs.helsinki.fi/exampleapp/data.json| M[Server]
    M --> N[" new_note_spa JSON data: [{'message': 'note created'}, ...]"] 
    %% the brower executes the callback funcion that renders the notes