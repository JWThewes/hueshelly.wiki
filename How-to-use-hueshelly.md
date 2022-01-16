Using hueshelly is quite simple. Just download a prebuilt binary from the releases section or build from source if you prepare.

* Place config.json next to the binary. The config.json needs to have the following format: [config.json](https://github.com/JWThewes/hueshelly/blob/main/config.json)

* Inside the config.json enter a hueUser you created on your Hue bridge. See [Hue user creation](https://developers.meethue.com/develop/get-started-2/)

* Launch the hueshelly binary. You can look at the log output or invoke http://localhost:<port>/groups (default port is 8090) to see if hueshelly is able to get all your groups and lights from the hue bridge.

* Enter your hueshelly URL as an I/O action on you shelly for On and Off. 

  * This images demonstrates your URL if hueshelly is running on port 8090 and you want to toggle a light with the id 16:

  [[/images/singleLightIoOn.png|Image showing Shelly configuration for a single light with an I/O action for On]]

  [[/images/singleLightIoOff.png|Image showing Shelly configuration for a single light with an I/O action for Off]]

  * This images demonstrates your URL if hueshelly is running on port 8090 and you want to toggle all lights inside a group named 'Küche':

  [[/images/singleLightIoOn.png|Image showing Shelly configuration for a hue group with an I/O action for On]]

  [[/images/singleLightIoOn.png|Image showing Shelly configuration for a hue group with an I/O action for On]]

