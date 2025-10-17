flowchart TD
    A[user writing something into the text field] -->| when user clicks 'save' button| C[browser will send the user input to the server ]
    C -->|POST to server /notes https://fullstack-exampleapp.herokuapp.com/new_note| D[Server]
    D --> E[browser]
    E -->|GET to reload the note page https://studies.cs.helsinki.fi/exampleapp/notes| F[Server]
    F --> G[HTML document] 
    G -->|GET https://studies.cs.helsinki.fi/exampleapp/main.css| I[Server]
    I --> J[css file]
    J -->|GET https://studies.cs.helsinki.fi/exampleapp/main.js| K[Server]
    K --> L[JavaScript file] 
    %% The browser starts executing the JS code that fetches the JSON from the server
    L --> |GET https://studies.cs.helsinki.fi/exampleapp/data.json| M[Server]
    %% Represent JSON as plain text with single quotes to avoid parsing errors
    M --> N["JSON data: [{'content': 'reload', 'date': '2025-10-16'}, ...]"]
    %% The browser executes the callback function that renders the notes
