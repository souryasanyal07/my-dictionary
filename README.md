# my-dictionary
This is a simple web app that shows the type and meaning of any English word
## How it works
1. The user types a word and clicks **Search**.
2. The app sends a `GET` request to the API.
3. If the response is successful, it reads the JSON and shows the result.
4. Otherwise, it shows "Word not found"


## API Testing
**Tool:** Requestly API Client
**API tests:** [Dictionary.requestly.json](Dictionary.requestly.json)

**Base URL:** `https://api.dictionaryapi.dev`
