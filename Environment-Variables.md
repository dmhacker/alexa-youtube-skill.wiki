| Environment Variable     | Default Value | Description |
| ------------------------ |:-------------:| -----------:|
| HEROKU_APP_URL           | https://dmhacker-youtube.herokuapp.com | The Heroku server to connect to for video downloads. |           
| DISABLE_INTERACTIVE_WAIT | false                                  | Prevent Alexa from making wait checks. |
| CACHE_POLLING_INTERVAL   | 5000                                   | How often the Lambda server queries the Heroku cache. |
| ASK_INTERVAL             | 45000                                  | Delay in ms between wait checks. Interactive mode only. |