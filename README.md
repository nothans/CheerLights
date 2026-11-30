# CheerLights

[CheerLights](https://cheerlights.com) is an Internet of Things project, started by [Hans Scharler](https://nothans.com) in 2011, that lets lights all over the world share one color.
Anyone can change the color, and every connected light follows.

This repository holds the original CheerLights examples, from 2011 to 2016.
The current code lives in the [CheerLights organization on GitHub](https://github.com/cheerlights): the firmware for ESP32 lights, the libraries for Python, Rust, Arduino, MATLAB, Perl, and JavaScript, the Home Assistant integration, and more.

## Change the color

Type `/cheerlights` on the [CheerLights Discord](https://cheerlights.com/discord) and pick a color, or [post on Bluesky](https://cheerlights.com/cheerlights-on-bluesky/) with #cheerlights and a color.
When CheerLights started, the color was set on Twitter; tweets no longer change it.

## Read the color

The [Learn page](https://cheerlights.com/learn/) lists every feed, including the ThingSpeak channel these examples read (channel 1417) and the MQTT broker at `mqtt.cheerlights.com`.

## What is in this repository

| Folder | What it is |
|---|---|
| `GE-35_Lights` | Arduino sketches for GE Color Effects (G-35) holiday lights, by Ethernet, a Digi ConnectPort, or an ioBridge module. |
| `FastLED` | An Arduino Ethernet sketch that colors a LED strip with the FastLED library. |
| `RGB_LED` | An Arduino with an RGB LED, fed by an ioBridge Iota. |
| `Infrared` | A Particle Photon that sends the color to infrared-controlled lights. |
| `MATLAB` | Reading the latest color from the ThingSpeak channel in MATLAB. |
| `Digital` | A script for an object in Second Life. |

They read `http://api.thingspeak.com/channels/1417/field/1/last.txt` and still show how CheerLights began, but some of the hardware and services they use are gone.
For a new light, start from the [install page](https://cheerlights.github.io/cheerlights-esp32/), which puts the CheerLights firmware on an ESP32 from the browser.

## License

[BSD 2-Clause](LICENSE)
