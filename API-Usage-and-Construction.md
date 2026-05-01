## API Usage
In order to determine the content to load for an individual user's collection, we parse the user's collectionDB for stored identifiers to be used with external APIs to render images and collection item descriptions. The inherent limitation of doing this is the time used to make the API calls. To mitigate this, we save the information received the first time we receive it. This allows us to query our database for the information before the API if it exists in our system.<br>

Currently Utilized External APIs: [Apitcg](https://apitcg.com), [Rebrickable](https://github.com/xxao/rebrick), [internetarchive](https://github.com/jjjake/internetarchive), [TMDb](https://github.com/adamayoung/TMDb)

In addition to writing methods for connecting to external servers, gathering information from our own database quickly is also very important. Utilizing streamlit's integrated sql connection, we are able to identify exactly the information we need to render and request from the external servers.

<br>

## API Construction
To make sure our application is not a buffering mess, we will utilize asynchronous sessions and load content as it is received. 

**Current Usage:**<br>
As we have seeded thousands of collectibles to our database, we no longer call the individual APIs within the memorabiliacs code. Instead, we synced all of the seeded data with an indexing service (algolia) to provide a comprehensive and strong search feature to the users. This allows us to directly configure searchable fields, avoid missed search results from minor typos, and include search results that are only somewhat related to the search query for additional suggested results. This achieved using our search_algolia method:
``` def search_algolia(query: str, index_name: str, max_results: int = 10): ```<br><br>
**query:** The text search query that the user types into the search bar. (Could contain name, health, or any other attribute)<br>
**index_name:** The index in algolia the method runs the query on. These indexes are seperated by collectible type (Pokemon, MTG, Music, etc.)<br>
**max_results:** The max results returned by the method, defaulted to 10 to avoid over computing simple results.<br>

### Scanner/Upload for UPC

```
#  Decodes barcodes from images using pyzbar library
__decode_barcodes(image: Image.Image): -> list[dict[str,str]

# creates ~60 different variants of the original image to scan (grayscale, contrast, sharpening, scaling, rotation) to improve barcode detection (probably should make the default at some point as even with the enhancements it's barely slower)
_enhance_variants(image: Image.Image) -> list[Image.Image]:

# just the original decode but for the multiple variants
_decode_with_enhancements(image: Image.Image) -> list[dict[str, str]]:

# formatting enforncement to remove hyphens and spaces from the different types of barcodes for upcitemdb 
_normalize_payload(payload: str) -> str:

# Classifies barcodes by their available type. Currently supported ones are: UPC-A, UPC-E, EAN-13, EAN-8, ISBN-10, and ISBN-13. Need to limit to just EAN-13 and UPC-A at some point but for now it's good
# _classify_code(code: str, barcode_type: str) -> str:

# Filters and deduplicates decoded barcodes to extract only supported formats previously mentioned
_extract_supported_codes(decoded: list[dict[str, str]]) -> list[dict[str, str]]:

# Converts the user uploaded image to a PIL image for processing
_load_image(uploaded_file: st.runtime.uploaded_file_manager.UploadedFile) -> Image.Image:
```
<br>
<br>
<br>
**Previously implemented API methods:**<br>
* **Utilizing apitcg:** ``` get_cards(game: str, id: str)->json object ```<br><br>

This method returns descriptive information about the card we have searched for.<br><br>
**game:** This represents the trading card game we are searching for (Pokemon, Yugioh, One Piece TCG).<br>
**id:** This represents the field we are using to search for this card. For our use, the 'id' field will be the best as it is a unique identifier for the card. Using this, we can render images of the cards hosted by the external server. 


* **Utilizing apitcg:** ``` get_cards2(game: str, id: list[str])-> dict ```<br><br>
This method utilizes the previous apitcg method to return a list of dictionaries of game cards. 


* **Utilizing rebrickable:** ``` search_minifigs_rebrickable(query:str, max_results):->dict ```<br><br>
Search Rebrickable for minifigs matching `query` (query can be part of any attribute present in the json, such as name or minifig_id)<br><br>
**query:** the query string to search for<br>
**max_results:** Default is 10. Maximum number of results to return<br>
Returns a list of dicts with keys: name, minifig_id, image_url

* **Utilizing rebrickable:** ``` search_sets_rebrickable(query:str, max_results):->dict ```<br><br>

Search Rebrickable for sets matching `query`<br><br>
**query:** the query string to search for<br>
**max_results:** Default is 10. Maximum number of results to return<br>
Returns a list of dicts with keys: name, set_id, image_url, num_parts, year

* **Utilizing internetarchive:** ``` search_internetarchive(creators: str, title: str, max_results: int)->dict ```<br><br>

Search Internet Archive for audio items filtered to Vinyl or CD formats.<br><br>
**creators:** comma-separated list of creators to search (OR'd together)<br>
**title:** title or comma-separated titles to search (OR'd together)<br>
**max_results:** maximum number of results to return (default 10)<br>
Returns a list of dicts with keys: identifier, title, creator, thumbnail, format

* **Utilizing TMDb:** ``` search_movies(query:str, max_results):->dict ```<br><br>

Search TMDB for movies matching `query`.

**query:** the query string to search for<br>
**max_results:** Default is 10. Maximum number of results to return<br>
Returns a list of dicts with keys: title, release_date, overview, poster_path, tmdb_id

