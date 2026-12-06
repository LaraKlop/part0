```mermaid
sequenceDiagram
participant browser
participant server

browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/spa
server -->> browser: HTML document

browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
server -->> browser: loading css file

browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
server -->> browser: loading Javascript file

browser ->> server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
server -->> browser: Javascript code fetches JSON data

%% the user fills in a note on the form%%
browser ->> server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
server --> browser: 201 (note created)
```
