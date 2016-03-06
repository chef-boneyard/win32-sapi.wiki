### Description

The win32-sapi gem is a wrapper for the Microsoft Speech API, version 5. It is mostly just a nice wrapper around the WIN32OLE library, which is part of the Ruby standard library.

### Usage

```
require 'win32/sapi5'
include Win32

v = SpVoice.new
v.Rate = 1
v.Speak("Shall we play a game?")
v.Speak("This sounds normal <pitch middle = '-10'/> but the pitch drops half way through", SpVoice::SPF_IS_XML)

voices = v.GetVoices

0.upto(voices.Count - 1).each do |n|
  id = voices.Item(n).Id
  p id
  v.voice = id if id =~ /sam/i
end
