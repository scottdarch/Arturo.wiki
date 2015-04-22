(Also see the [Arturo homepage](http://32bits.io/Arturo/))

## Why did Arturo rename ino to ano when it forked?

While I ([scottdarch](https://github.com/scottdarch)) did contact the [ino](http://inotool.org) maintainers and received a tacit blessing to fork ino I have not had extensive contact with them nor am I continuing to collaborate with them. As such I wanted to let them keep their own name space in case they changed their mind and resumed ino development.

I also have a different philosophy governing Arturo development, namely; I'm evolving it to be more about generating autonomous gnu makefiles and less about trying to be a builder itself. While the ano script will continue to support non-build functionality like upload, serial, list-boards, etc (e.g. in the future it will support downloading and installing new board definitions) I foresee the most common task being something like:

```
> ano init then make-gen
> make
```

This difference will be first manifest in Arturo 2.0 now in active development which is a 90% rewrite of the original ino codebase.