## API Usage
In order to determine the content to load for an individual user's collection, we parse the user's collectionDB for stored identifiers to be used with external APIs to render images and collection item descriptions.<br>

Currently Utilized External APIs: [Apitcg](https://apitcg.com), [Rebrickable](https://github.com/xxao/rebrick), [discogs_client](https://github.com/joalla/discogs_client)

In addition to writing methods for connecting to external servers, gathering information from our own database quickly is also very important. Utilizing streamlit's integrated sql connection, we are able to identify exactly the information we need to render and request from the external servers.

<br>

## API Construction
To make sure our application is not a buffering mess, we will utilize asynchronous sessions and load content as it is received. 

Currently implemented API methods:<br>
* **Utilizing apitcg:** ``` get_cards(game: str, id: str)->json object ```<br><br>

This method returns descriptive information about the card we have searched for.<br><br>
**game:** This represents the trading card game we are searching for (Pokemon, Yugioh, One Piece TCG).<br>
**id:** This represents the field we are using to search for this card. For our use, the 'id' field will be the best as it is a unique identifier for the card. Using this, we can render images of the cards hosted by the external server.
