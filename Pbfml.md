# Transpiling your BFML document
After writing your BFML document, having read the BFML page, the next step is to make it actually viewable in a web browser. Pbfml makes this possible by converting your BFML file to HTML, which you can then view in a web browser. To generate an HTML file from your BFML file, use the command:
```sh
pbfml <filename>
```
This outputs the generated HTML into a file called `out.html`. If you want a specific output name, run `pbfml` with the `-o` option:
```sh
pbfml <filename> -o <outputname>
```
The generated HTML will be put in the file with the desired name.

## Writing BFML for pbfml
Generally, writing BFML for pbfml is straight-forward as long as you have read the [BFML](https://github.com/Rasmustex/pbfml/wiki/BFML) wiki page. That said, there is something you can do to make pbfml transpile your document efficiently:

### Repetitions
As mentioned in [BFML](https://github.com/Rasmustex/pbfml/wiki/BFML), `++++++++` can also be written as `+8`, meaning that you write the operation and the amount of times you want it to run (`+n` will increment the cell `n` times). This goes for the `+-<>` operators.

It is ***highly*** recommended that you make use of this repetition notation instead of manually writing the instruction `n` times. It looks a lot more clean, and more importantly, pbfml will be a lot more time efficient if you write your BFML document this way.

### Other important things to note
Pbfml implements an infinite tape.