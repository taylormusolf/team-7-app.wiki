-users (can be patients or emts)
 - id
 - emt? do you have clearance to see medical records?
 - first
 - last
 - email
 - photo (optional)
 - birth date
 - gender
 - OAUTH ? what do we need to store for login/signup.
 - height / weight

-records (Healthkit could cover this but as plan B we could have a simple table)
 - id
 - user_id
 - allergies
 - existing medical conditions
 - surgeries
 - emergency contact
 - prescriptions

-chats
 - id
 - emt_id
 - record_id
 - messages (array)

-flashcards
 - id
 - language
 - phrase
 - image
 - user_id (optional)
 
