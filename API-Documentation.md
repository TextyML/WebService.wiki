# Übersicht
- [Get Features](#get-features)
  * [URL](#url)
  * [Method:](#method)
  * [URL Params](#url-params)
  * [Data Params](#data-params)
  * [Success Response:](#success-response)
  * [Error Response:](#error-response)
  * [Beispiel:](#beispiel)
  * [Notes:](#notes)
- [Andere Funktion](#andere-funktion)

=================
# Get Features
  Hole alle Feature für einen Text.

## URL

  `/get_feature`

## Method

  `POST`
  
## URL Params
   **Benötigt:**
 
   `features=[string]`
   >Features getrennt durch , 

## Data Params
   **Benötigt:**

   `text=[text]`

## Success Response

  * **Code:** 200 <br />
    **Content:** `{ feature_name : 12 }`
 
## Error Response

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Cannot continue" }`

  * **Code:** 501 SERVICE NOT AVAILABLE <br />
    **Content:** `{ error : "Service not available" }`

## Beispiel

  `POST text=text   /get_feature?features=text_length,named_entities`

## Notes

Bis jetzt nichts

---

# Andere Funktion