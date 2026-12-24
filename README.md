# Radios

A page with large text buttons for listening to live radio, designed for a visually impaired person.
One tap announces the station and starts the stream, a second tap stops it.
The interface is in French.

To change a station, edit the `STATIONS` list in `index.html`.

## Mediapart

An optional extra button plays the "Articles lus" podcast, resumes where it was stopped and moves on to the next article. While an article plays, the button splits into "stop" and "next". It needs a subscriber's private feed link, which is stored on the device only. To set it, open the page once with `#mediapart=LINK` at the end of the address. An empty link removes the button.

**Never commit a private feed link to this repository.**

## Icon

The app icon (`radio`) comes from [Material Design Icons](https://pictogrammers.com/library/mdi/) (Pictogrammers), under the Apache 2.0 license. See `LICENSE-icons.txt`.

## Font

[Atkinson Hyperlegible Next](https://github.com/googlefonts/atkinson-hyperlegible-next), designed for low-vision readers, under the SIL Open Font License 1.1. See `LICENSE-font.txt`.

## License

The code is under the MIT license (see `LICENSE`). The font and the app icon keep their own licenses. The radio streams and station names belong to their broadcasters and are not covered.
