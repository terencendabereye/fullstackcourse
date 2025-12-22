sequenceDiagram
    participant browser
    participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    
    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server->>browser: the HTML file
    deactivate server

    activate server
    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    server->>browser: the CSS file
    deactivate server
    
    activate server
    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    server->>browser: the JS file
    deactivate server

    activate server
    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    server->>browser: the list of notes in a JSON file
    deactivate server

    activate server
    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/favicon.ico
    server->>browser: the favoicon
    deaactivate server