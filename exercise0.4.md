```mermaid
sequenceDiagram
participant browser
participant server

browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/notes
activate server
server -->> browser: HTML document
deactivate server

browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
activate server
server -->> browser: css file
deactivate server

browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
activate server
server -->> browser: the Javascript file
deactivate server

%%The Javascript starts fetching the JSON data from the server%%
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
activate server
server-->>browser: JSON data containing notes
deactivate server
    
%%Now the user sees the clickable form with the css styling%%
%%User clicks on form and types a new note%%
browser ->> server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
server -->> browser: status code 302, redirect to location: Notes

%%the browser reloads the Notes page, now containing the new line of text%%
browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/notes
browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
server -->> browser: css file
browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
server -->> browser: the Javascript file
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
server-->>browser: JSON data containing notes
```
