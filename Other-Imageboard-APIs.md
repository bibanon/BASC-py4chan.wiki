An Application Programming Interface (API) is a simple method of transmitting basic data between server and client, without all the HTML extras.

Most APIs use JSON and AJAX output.

APIs are critical to the [BASC-Archiver](https://github.com/bibanon/BASC-Archiver), since it relies on wrappers to add support for an imageboard.

## chan.arc

The Bibliotheca Anonoma StoryCorps mandates that all JSON in the chan.arc follow 4chan API conventions. Thus, any content from 420chan or Fuuka must be converted to the 4chan API standard. 

> If the 4chan API starts to change their variables (which I doubt they will do), we will need to define our own...

## 4chan

The 4chan API was one of Moot's most important reforms. The API eased the load on 4chan's servers by allowing mobile apps to obtain thread data in a more robust way, instead of having to 

### Old 4chan archives

Before the advent of the 4chan API, threads were saved by using the "right-click save as" function in most browsers. This saved a direct snapshot of 4chan's HTML output.

We need to convert this HTML output back into 4chan API, for the `chan.arc` standard. Perhaps we will need to invent a tool called **BASC Anachronos** to do this.

## 420chan

## FoolFuuka

The new FoolFuuka based 4chan archivers use a unique API that predates the 4chan API. Thus, it uses many different tags. 

## 7chan

7chan does not have an API. However, the Chanu developer might have [a secret API made just for them.](https://7chan.org/7ch/res/8107.html)

## Other chans

All the other chans usually do not support an API, since they predate the idea. We will have to use BeautifulSoup to parse the HTML directly.