The Tweeter And MonkeyMan wiki.

## An Example Tweet
![Example Tweet](http://i.imgur.com/7hCRkk0.png)
* [Live Twitter Profile](https://twitter.com/Weather56RLower)

## The BME 280 Board
![BME 280 Board](http://i.imgur.com/rVfdUx3.png)
* [Purchased From Sparkfun](https://www.sparkfun.com/products/13676)
* [Hardware Installation Guide-ish](https://learn.adafruit.com/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout/overview)

## The PI and Breakout Board
![PI 2 and Breakout Board](http://i.imgur.com/I44JeVn.jpg)

##Using crontab to automate capture
     # m h  dom mon dow   command
     */1  * * * * /home/pi/FTP/DataCollect/tweeter/monkeyman.capture.py > /tmp/monkeyman.capture.run
     */15    * * * * /home/pi/FTP/DataCollect/tweeter/tweeter.tweet.py > /tmp/tweeter.tweet.run
