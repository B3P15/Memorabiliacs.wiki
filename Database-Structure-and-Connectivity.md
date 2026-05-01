# Database Structure
After some experimentation and consideration, we realized that SQL was not the right choice for our needs. Due to the varying structure of the data we will be storing, a nosql option that allows for cascading data paths is better suited for our application. We have migrated our database (nosql firestore db) and authentication to Firebase<br>

Shown below is the basic structure of the data within our database:
```
Users:  {
   UserID : UUID,
   Collections: {
      DefaultCollection_type : [item1, item2],
      Pokemon_Pokemon: [{dict with card 1 info}, {dict with card 2 info}] -> (Each card dict contains {items} and {settings})
   },
   base: str, (user custom theme)
   backgroundcolor : str, (user custom theme)
   font: str, (user custom font)
   textcolor: str, (user custom textcolor)
   email: str,
   username: str
}

Pokemon: {
   CardID:{
      flavorText: str (descriptive text for the card),
      hp: int (the hp of the card),
      image: str (the url of the image to be loaded when content is rendered),
      name: str (the name of the pokemon)   
   }
(This is just the format for the pokemon data, a lot more than 1 card exists)
}

Music: {
   MusicID:{
      format: str (a description of the movie),
      image: str (the url of the image to be loaded when content is rendered),
      release_date: str,
      title: str
   }
}
Movies: {
   MovieID:{
      overview: str (a description of the movie),
      image: str (the url of the image to be loaded when content is rendered),
      release_date: str,
      title: str
   }
}
```
# Database Connectivity
We access our database using streamlit and firebase using a backend service account. The user's collectibles (within their collections) are formatted as a list of references to the collectables contained in the outer storage (Movies, Pokemon, Music, etc). Using the generate_collections method, with the name of the collection as an input, the list of dictionaries representing the collectables can be generated. <br><br>

Using this list, the front end can iterate through and generate all of the content within a user's collection.<br><br>

### Additional Setup
During sprint 3, we migrated our application secrets to our google cloud project. This ensures that secrets are being accessed appropriately and are protected as intended. Some setup is required for the connection to google cloud secret manager, those steps can be found below:
1. Install google cloud CLI
2. Run ```gcloud init``` in powershell (select Y to login, n to computation range/location)
3. Run ```pip install google-cloud-secret-manager```
4. Run ```gcloud auth application-default login``` to save default credentials
<br>
We also implemented algolia indexing to allow searching within our firestore database. The required libraries are implemented in the requirements.txt file. No additional set up is required as long as connectivity to the google cloud secret manager has been configured.

# Seeding Data
Data, such as Pokémon cards, items, and music, has been taken from their respective api's and transferred into our database. Users each have their own collection of Pokémon cards and there are big lists for music and movies. This allows us to view how our website works and troubleshoot any problems we encounter.<br>

So far, we have seeded data for Pokemon Cards, OnePiece Cards, Dragonball Cards, Digimon Cards, Rebrickable sets/minifigs, and Some movies. As users add custom collectibles and utilize the UPC scanning functionality, their information will be added to our database as well.

All current data has been seeded with the upload_pokemon_data function in backendfuncs.py, with the field's template modified for each respective collectible.

# Data and Resource Caching
One inherent issue with how Streamlit operates is that every time a page is refreshed or a page element is interacted with that triggers an action, the entire page script reruns. To avoid unnecessary authentication calls and database resource usage, we utilize Streamlit's built in caching features. This enables us to store the returns of functions associated with input parameters, allowing for multiple collections within a user's profile to be cached simultaneously, reducing the loading time.

# Google Cloud Storage
To enable users to upload custom collectibles and images, we created a google cloud storage bucket within our firestore project. This allows us to store actual image files as opposed to the urls we host for the seeded collectibles. This does require some translation at runtime to generate an image url with a ttl from the google cloud storage image path. However we ensured this translation will be consistent by storing user uploads in a bucket subfolder that is named using the user id. This ensures that users can only ever access the images that they have uploaded themselves.
