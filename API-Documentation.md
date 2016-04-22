**which_config**
----
  _The documentation below is your roadmap to get started. This application is meant to record and broadcast events in your development environment. See live activity or post yours._

* **URL**

  https://which-config.herokuapp.com/api/configs

* **Supported Methods:**
  
  `GET` | `POST`
  
* **Data Params**

  Example: `config[owner]=tom&config[config_handle]=spacemacs`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** `{"config":{"owner":"tom","config_handle":"spacemacs"}}`
 
* **Error Response:**

  When sending invalid parameters, such as when you're missing `owner` or `config_handle`. Example:
  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{"errors":[{"owner":"can't be blank"}]}`

* **Sample GET:**

  `/api/configs/`

  ```
  {
    "configs":
      [
        {"owner":"tom","config_handle":"spacemacs"},
        {"owner":"jerry","config_handle":"spacemacs"},
        {"owner":"fred","config_handle":"spacemacs"}
      ]
  } 
  ```

  `/api/configs/1`

  ```
  {
    "config":
      {"owner":"tom","config_handle":"spacemacs"}
  } 
  ```