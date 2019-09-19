

1. [Generate User Token with Firebase Admin SDK](https://github.com/mozilla-tw/mango_backend/blob/d06d9b7955e39d340dea18cfc9c68988c1ddb62e/src/main/java/org/mozilla/msrp/platform/user/UserRepository.kt#L39). 
Parameters: Firefox_uid, Firefox_email.
We need to expose a testing API to generate JWT from our server(service-account.json required)


2. Mimic the behavior of Firebase Android SDK to get the user Token. [See](https://identitytoolkit.googleapis.com/v1/accounts:signInWithCustomToken?key=AIzaSyDDCCFiRzQSdwmn6X3lQWto7yNj4J75Thw) 

3. Use Postman for mock data, API endpoints.... etc (TBD)




