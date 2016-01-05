# Playing audio
Playing audio is pretty simple. This client relies on ffmpeg to do all the resampling and downmixing. So make sure you have ffmpeg installed and in your PATH on your system. To play audio you can use the clients playAudio() function. The play audio function takes only a filename.

So to play a file you do something like:
```javascript
client.playAudio('myfile.mp3');
```

## Setting the output volume
Setting the output volume is just as easy as playing audio. The clients setVolume() function takes any number.

For example:
```javascript
client.setVolume(0.4);
```