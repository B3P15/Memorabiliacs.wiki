# Database Structure
After some experimentation and consideration, we realized that SQL was not the right choice for our needs. Due to the varying structure of the data we will be storing, a nosql option that allows for cascading data paths is better suited for our application. We have migrated our database (nosql firestore db) and authentication to Firebase<br>

Shown below is the basic structure of the data within our database:
```
Users:  {
   UserID : UUID,
   Collections: {
      DefaultCollection : [item1, item2],
      Pokemon: [reference to pokemon card with id="base1-1", reference to pokemon card with id="bw10-11"]
   },
   base: str, (user custom theme)
   backgroundcolor : str, (user custom theme)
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

Using this list, the front end can iterate through and generate all of the content within a user's collection.

# Seeding Data
Data, such as Pokémon cards, items, and music, has been taken from their respective api's and transferred into our database. Users each have their own collection of Pokémon cards and there are big lists for music and movies. This allows us to view how our website works and troubleshoot any problems we encounter.
