(Also see the [Arturo homepage](http://32bits.io/Arturo/))

## Why did Arturo rename ino to ano when it forked?

While I ([scottdarch](https://github.com/scottdarch)) did contact the [ino](http://inotool.org) maintainers and received a tacit blessing to fork ino I have not had extensive contact with them nor am I continuing to collaborate with them. As such I wanted to let them keep their own name space in case they changed their mind and resumed ino development.

I also have a different philosophy governing Arturo development, namely; I'm evolving it to be more about generating autonomous gnu makefiles and less about trying to be a builder itself. While the ano script will continue to support non-build functionality like upload, serial, list-boards, etc (e.g. in the future it will support downloading and installing new board definitions) I foresee the most common task being something like:

```
> ano init then make-gen
> make
```

This difference will be first manifest in Arturo 2.0 now in active development which is a 90% rewrite of the original ino codebase.

## Why does Arturo exist when the Arduino IDE now [comes with its own commandline](https://github.com/arduino/Arduino/blob/master/build/shared/manpage.adoc)?

The Arduino IDE has been evolving beyond a simple text editor to also being a general cross compilation toolchain. The recent modifications in 1.6.2 to implement their own [3rd party Hardware specification](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5---3rd-party-Hardware-specification) reveal a direction for the arturo.cc project which promises to support many more hardware vendors and board variants in the Arduino toolchain.

We like this direction and are supporting it by providing a second (as far as we know we're the second) implementation/consumer of the 3rd party hardware specification. For most standards one of the prerequisites to wider adoption is multiple, independent implementations of the standard and we hope to both encourage stabilization of the various boards, platforms, and programmers .txt formats and wider adoption of these conventions by hardware manufacturers (ano support for raspberry pi anyone?).

Another reason is that the Arduino IDE/toolchain still severely limits the users' options in terms of code organization and structure, such as having one main sketch, having that main sketch in a folder of the same name, and having all source files in the same directory. Arturo provides strives for more flexibility, and allows for include folders, flags, and other settings that give you more control over how your code is organized.

Arturo is also purely python and gnu make whereas the Arduino command line still invokes Java. So ... because not Java.